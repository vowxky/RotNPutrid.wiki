# How to Add Armor to the Rot System

By default, **Rot N' Putrid** applies the **rot debuff** to **iron, chainmail, and netherite armor**. If you want to **extend** the effect to other armor types, you need to register them in the system.

## 🔧 **Registering New Armor**
To **add an armor to the rot system**, you must use:

```java
RottenArmorUtils.registerRottenArmor(MyCustomArmorMaterial.MY_ARMOR);
```

### **📌 Example Code:**
```java
RottenArmorUtils.registerRottenArmor(ArmorMaterials.GOLD);
```
🔹 This will make **gold armor** also suffer from the **rot effect**, reducing its defense when the player is affected by rot.

## 📌 **Understanding the Code**
### `RottenArmorUtils.java`
```java
public class RottenArmorUtils {
    private static final Set<ArmorMaterials> METAL_ARMORS = new HashSet<>();

    public static void registerRottenArmor(ArmorMaterials material) {
        METAL_ARMORS.add(material);
    }

    public static boolean isRotAffected(ArmorMaterial material) {
        return (material instanceof ArmorMaterials armorMat) && METAL_ARMORS.contains(armorMat);
    }

    public static void registerDefaults() {
        registerRottenArmor(ArmorMaterials.IRON);
        registerRottenArmor(ArmorMaterials.CHAIN);
        registerRottenArmor(ArmorMaterials.NETHERITE);
    }
}
```

## ✅ **Final Notes**
- Call `RottenArmorUtils.registerRottenArmor(YOUR_ARMOR_MATERIAL);` **during initialization**.