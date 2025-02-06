# How to Add Custom Blocks to the Rot System

In **Rot N' Putrid**, certain **metal blocks decay over time**, applying the **Rotten Tumour effect**. If you want to register **new blocks** to be affected by this system, follow the steps below.

## 🔧 **Registering a Custom Block**
To **add a custom block** that will decay under rot, use:
```java
RottenTumourUtils.registerRottenBlock(MyCustomBlock.BLOCK_INSTANCE, duration, range);
```

### **📌 Example Code:**
```java
RottenTumourUtils.registerRottenBlock(Blocks.GOLD_BLOCK, 3000, 8);
```
- **`Blocks.GOLD_BLOCK`** → The block being registered.
- **`3000`** → Duration in ticks before full decay.
- **`8`** → The radius of the rot effect.

## 📌 **Understanding the Code**
### `RottenTumourUtils.java`
```java
public class RottenTumourUtils {
    private static final Map<Block, RottenEffectData> ROTTEN_EFFECTS = new HashMap<>();

    public static void registerRottenBlock(Block block, int duration, int range) {
        if (ROTTEN_EFFECTS.containsKey(block)) {
            Constant.LOGGER.warn("Block {} is already registered and will not be overwritten.", block);
            return;
        }
        ROTTEN_EFFECTS.put(block, new RottenEffectData(duration, range));
    }

    public static int getRottenRange(Block block) {
        return ROTTEN_EFFECTS.getOrDefault(block, new RottenEffectData(0, 0)).getRange();
    }

    public static int getRottenTime(Block block) {
        return ROTTEN_EFFECTS.getOrDefault(block, new RottenEffectData(0, 0)).getDuration();
    }

    public static boolean isValidBlock(Block block) {
        return ROTTEN_EFFECTS.containsKey(block);
    }

    public static void registerDefaults() {
        registerRottenBlock(Blocks.IRON_BLOCK, 2400, 5);
        registerRottenBlock(Blocks.COPPER_BLOCK, 400, 10);
        registerRottenBlock(Blocks.NETHERITE_BLOCK, 36000, 20);
    }
}
```

## ✅ **Final Notes**
- Call `RottenTumourUtils.registerRottenBlock(YOUR_BLOCK, duration, range);` **during initialization**.
