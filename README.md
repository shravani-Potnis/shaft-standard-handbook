"""
Shaft & Standard Handbook - Extended Python Design & Standards Suite
Author: Shravani Potnis (USN: 2JR25ME028)
Organization: DLithe Consultancy Services Pvt. Ltd.
"""
from dataclasses import dataclass, asdict
import csv, json, math
from typing import Dict, List, Tuple

@dataclass(frozen=True)
class ShaftMaterial:
    name: str; sut_mpa: float; syt_mpa: float; e_gpa: float; g_gpa: float; density_kg_m3: float

MATERIAL_DB: Dict[str, ShaftMaterial] = {
    "C40": ShaftMaterial("C40 / AISI 1040", 600, 350, 205, 79, 7850),
    "C45": ShaftMaterial("C45 / AISI 1045", 650, 380, 205, 80, 7850),
    "EN8": ShaftMaterial("EN8 (080M40)", 620, 370, 205, 79, 7850),
    "EN19": ShaftMaterial("EN19 / AISI 4140", 920, 680, 210, 81, 7850),
    "EN24": ShaftMaterial("EN24 / AISI 4340", 1050, 800, 210, 81, 7850),
    "SS304": ShaftMaterial("Stainless Steel 304", 540, 240, 193, 77, 8000),
}

STANDARD_DIAMETERS_MM = [10,12,14,16,18,20,22,25,28,30,32,35,38,40,42,45,48,50,55,60,65,70,75,80,85,90,95,100]
KEY_TABLE: List[Tuple[float,float,float,float]] = [
    (12,17,5,5), (17,22,6,6), (22,30,8,7), (30,38,10,8), (38,44,12,8),
    (44,50,14,9), (50,58,16,10), (58,65,18,11), (65,75,20,12), (75,85,22,14)
]

@dataclass
class DesignInput:
    power_kw: float; speed_rpm: float; bending_moment_nm: float; span_m: float
    material_code: str = "C45"; fos: float = 3.0; km: float = 1.5; kt: float = 1.2
    has_keyway: bool = True; hollow_ratio_k: float = 0.0; max_twist_deg_per_m: float = 1.0

def analyze_shaft(inp: DesignInput) -> dict:
    mat = MATERIAL_DB[inp.material_code]
    torque_nm = (9550.0 * inp.power_kw) / inp.speed_rpm
    t_eq_nm = math.sqrt((inp.km * inp.bending_moment_nm)**2 + (inp.kt * torque_nm)**2)
    tau_allow_mpa = (0.75 if inp.has_keyway else 1.0) * (0.5 * mat.syt_mpa / inp.fos)
    d_min_mm = (((16.0 * t_eq_nm) / (math.pi * tau_allow_mpa * 1e6 * (1 - inp.hollow_ratio_k**4)))**(1/3)) * 1000.0
    def twist(d_mm: float) -> float:
        d = d_mm / 1000.0
        j = math.pi * d**4 * (1 - inp.hollow_ratio_k**4) / 32.0
        return math.degrees(torque_nm / (mat.g_gpa * 1e9 * j))
    # smallest standard size that satisfies both strength and twist limits
    d_sel_mm = next(d for d in STANDARD_DIAMETERS_MM
                    if d >= d_min_mm and twist(d) <= inp.max_twist_deg_per_m)
    d_sel_m, d_in_m = d_sel_mm / 1000.0, (d_sel_mm * inp.hollow_ratio_k) / 1000.0
    j_m4 = (math.pi * (d_sel_m**4 - d_in_m**4)) / 32.0
    i_m4 = (math.pi * (d_sel_m**4 - d_in_m**4)) / 64.0
    theta_deg_m = math.degrees(torque_nm / (mat.g_gpa * 1e9 * j_m4))
    key_str = next((f"{b} x {h} mm" for d1, d2, b, h in KEY_TABLE if d1 < d_sel_mm <= d2), "Verify std") if inp.has_keyway else "None"
    mass_kg = (math.pi/4)*(d_sel_m**2 - d_in_m**2)*inp.span_m*mat.density_kg_m3
    w = (mass_kg * 9.81) / max(inp.span_m, 1e-6)
    delta_max = (5 * w * inp.span_m**4) / (384 * mat.e_gpa * 1e9 * i_m4)
    n_cr = (30 / math.pi) * math.sqrt(9.81 / max(delta_max, 1e-12))
    return {
        "material": mat.name, "torque_nm": round(torque_nm, 2), "equiv_torque_nm": round(t_eq_nm, 2),
        "d_min_mm": round(d_min_mm, 2), "selected_d_mm": d_sel_mm, "inner_d_mm": round(d_in_m*1000, 2),
        "key_size": key_str, "twist_deg_per_m": round(theta_deg_m, 4),
        "twist_check": "PASS" if theta_deg_m <= inp.max_twist_deg_per_m else "CHECK",
        "approx_ncr_rpm": round(n_cr, 1), "mass_kg": round(mass_kg, 2)
    }

if __name__ == "__main__":
    cases = [
        DesignInput(15.0, 720, 250.0, 1.2, "C45", 3.0, 1.5, 1.2, True, 0.0),
        DesignInput(45.0, 1440, 420.0, 1.0, "EN19", 2.5, 1.5, 1.2, True, 0.5),
        DesignInput(7.5, 1500, 110.0, 0.9, "SS304", 3.0, 1.5, 1.0, True, 0.0),
    ]
    results = [analyze_shaft(c) for c in cases]
    with open("shaft_results.json", "w") as jf: json.dump(results, jf, indent=2)
    with open("shaft_results.csv", "w", newline="") as cf:
        w = csv.DictWriter(cf, fieldnames=list(results[0].keys())); w.writeheader(); w.writerows(results)
    print("Exported shaft_results.json and shaft_results.csv")
