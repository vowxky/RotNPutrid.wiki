# 🚀 How to Add Rot N' Putrid as a Dependency

To include the **Rot N' Putrid** mod as a dependency in your **Fabric** project, follow these steps:

---

## 🏗 **1. Add the JitPack Repository**

To include the mod in your project, add the following repository to your `build.gradle` file:

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}
```

---

## 📦 **2. Add the Dependency**

Once JitPack is configured, add the following dependency in your `build.gradle`:

```groovy
dependencies {
    modImplementation "com.github.vowxky:RotNPutrid:${project.minecraft_version}-${rotn_version}"
}
```

### 🔧 **Replace:**
- 🟢 `${project.minecraft_version}` → The version of **Minecraft** you are using (this is usually predefined in project templates).  
- 🔵 `${rotn_version}` → The **Rot N' Putrid** version you want to use.

---

## 📜 **Available Versions**
📌 **[Check the latest releases](https://github.com/vowxky/RotNPutrid/releases)**

---

## 💡 **Example Usage**

If you are using **Minecraft 1.20.1**, add the following dependency:

```groovy
dependencies {
    modImplementation "com.github.vowxky:RotNPutrid:${project.minecraft_version}-1.0.0"
}
```

---