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

## ✅ **Final Notes**
- Call `RottenTumourUtils.registerRottenBlock(YOUR_BLOCK, duration, range);` **during initialization**.
