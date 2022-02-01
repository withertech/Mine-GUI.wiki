# Adding to Gradle

Mine GUI is built on Architectury, so it was designed to be used in architectury mods.

## For Architectury Mods
add this to your root build.gradle
```gradle
allprojects {
    repositories {
        maven { url "https://maven.withertech.com/repository/withertech/" }
    }
}

```
add this to your forge build.gradle
```gradle
dependencies {
    modImplementation "com.withertech:mine_gui-forge:1.0.3"
}
```
add this to your fabric build.gradle
```gradle
dependencies {
    modImplementation "com.withertech:mine_gui-fabric:1.0.3"
}
```
add this to your common build.gradle
```gradle
dependencies {
    modImplementation "com.withertech:mine_gui:1.0.3"
}
```
## For Fabric Only Mods
add this to your build.gradle
```gradle
repositories {
    maven { url "https://maven.architectury.dev/" }
    maven { url "https://maven.withertech.com/repository/withertech/" }
}
dependencies {
    modImplementation "com.withertech:mine_gui-fabric:1.0.3"
}
```
## For Forge Only Mods
add this to your build.gradle
```gradle
repositories {
    maven { url "https://maven.architectury.dev/" }
    maven { url "https://maven.withertech.com/repository/withertech/" }
}
dependencies {
    implementation fg.deobf("com.withertech:mine_gui-forge:1.0.3")
}
```