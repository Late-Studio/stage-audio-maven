# Music Stage Libraries Maven

Repositorio Maven dedicado para las librerías embebibles de **Music Stage Of Equipments**.

## Librerías publicadas

- `late.dev.stage:stage-audio-api:4.0.6`

## Uso en Gradle (mod externo de Fabric)

Con servidor dedicado:

```groovy
repositories {
    maven { url = 'https://maven.latervictor.dev' }
}

dependencies {
    implementation 'late.dev.stage:stage-audio-api:4.0.6'
    include 'late.dev.stage:stage-audio-api:4.0.6'
}
```

Alternativa directa desde GitHub (sin token):

```groovy
repositories {
    maven { url = 'https://raw.githubusercontent.com/Late-Studio/stage-audio-maven/main' }
}
```