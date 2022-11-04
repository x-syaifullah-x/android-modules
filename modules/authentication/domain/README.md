# Module Started Android Library

```bash
gradlew :module_name:publishToMavenLocal
```

```gradle
repositories {
    mavenLocal()
}

dependencies {
    implementation "id.xxx.module:module_name:$rootProject.ext.vModule"
}
```

---