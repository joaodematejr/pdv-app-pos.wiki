# ✏️ Como alterar o nome do pacote (applicationId)

Cada comerciante deve ter seu **applicationId** único para uso no Firebase.

## Como alterar

1. No Android Studio, clique com o botão direito no pacote (`com.demate.apppos`)
2. Vá em **Refactor > Rename**
3. Escolha a opção para renomear por partes (ex: `demate` → `joaosilva`)
4. Atualize o `applicationId` no `build.gradle`:

```gradle
defaultConfig {
    applicationId "com.joaosilva.pdv"
}

Atualize também no Firebase e baixe o novo google-services.json

