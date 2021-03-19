There are several distinct combat models, and unit/weapon systems which should be perhaps merged:

See these files:
* `cpp/common/CombatModels/MinimalDivisionLevel.h`
* `cpp/apps/LandTactics/LTUnitType.h`
* `cpp/apps/OrbitalWar/spaceCombat.h`
* `cpp/apps/FormationTactics/SoldierType.h`

### MinimalDivisionLevel.h

```c++
struct UnitType{
    int    armorClass;     // light[<10mm], medium[<50mm], heavy[<500mm], super heavy[>500mm]
    double size;           // [m]   => visibility and hit probability
    double supply;         // [kg/day]
    double weight;         // strategic   speed
    double baseCost;
    double speed_transit;  // [km/h] operational speed
    double speed_combat;   // [km/h] tactical    speed
    WeaponType* primary;    // this weapon is prefered
    WeaponType* secondary;  // used only when primary cannot be used
}
```

### LandTactics 

```
class LTGunType{ public:
    std::string name = "defaultGunType";
    double rps    = 0.1;           // [1] round per second
    int    nburst = 1;
    double vMuzzle     = 1000;     // [m/s]
    double caliber     = 0.00762;  // [m]
    double pMass       = 0.001;    // [kg]  projectile mass
    double crossArea   = caliber*caliber*0.25*M_PI;
    double balisicCoef = crossArea/pMass;   // [m^2/kg] aerodynamic_decceleration a = balisicCoef * v^2 * airDensity
    double AP      = 100;   // [mm]s
    double ExDMG   = 4e+6;  // [J] after penetration damage
    int    dmgType = 0;     // e.g. KineticEnergy, Explosive, Flame ...
    double spread       = 1.1; // tg(angular_spread),  spread = distance*fire_spread
};

class LTUnitType{ public:
    int kind = UnitKind::inf;
    std::string name = "defaultUnitType";
    Vec3d sz;
    Vec3d szAreas;
    int nGun=1;
    LTGunType* guns[nGunMax];
    // --- mobility
    double mass;
    double enginePower;
    double maxSpeed;
    // --- Armor
    double armorFront;
    double armorSide;
    double armorBack;
    double armorTop;
    double armorBottom;
    // ---  armor and defence
    double HP = 2.0;
    double recovery_rate   = 10.0;
 };
```