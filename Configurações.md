# SonarCloud

Essa issue foi baseada em: [https://community.sonarsource.com/t/nullpointerexception-for-gradle-integration/27430/29](https://community.sonarsource.com/t/nullpointerexception-for-gradle-integration/27430/29).

## Erro



## Passos para corrigir

Primeiramente, é preciso configurar o gradle corretamente, pois é um repositório multi-projetos.

ninja-fabric-sale
|-- seller-management
     build.gradle
.
.
.settings.gradle
build.gradle

1) Root project: ninja-fabric-sale
2) Remover o settings.gradle dos projetos internos.
3) Deixar o settings.gradle do projeto principal assim:

```
rootProject.name = 'ninja-fabric-sale'
include 'seller-management'
```

4) Tem que ir la no sonarCloud, no projeto que queremos analisar, clicar em: Administration -> Permissions, marcar para todos os usuários o checkbox de `Execute Analysis` e marcar tbm `Administer` para o usuário do repositório.

Acredito que isso seja necessário porque o projeto está vinculado à uma organização, que por sua vez é vinculada a esta conta do github.