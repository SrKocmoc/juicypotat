# JuicyPotato

Projeto C++ para pesquisa de segurança no Windows, associado ao estudo de autenticação, impersonação e elevação local de privilégios. Este repositório reúne o código-fonte, um projeto Visual C++ e artefatos de compilação.

A ferramenta principal é **JuicyPotato**. Os executáveis com nomes x64 e x86 são apresentados como variantes da mesma ferramenta; não são projetos independentes.

## Conteúdo do repositório

| Componente | Localização | Descrição |
| --- | --- | --- |
| Solução Visual Studio | [JuicyPotato.sln](JuicyPotato.sln) | Organização do projeto C++. |
| Projeto e fonte principal | [JuicyPotato.vcxproj](JuicyPotato/JuicyPotato.vcxproj) e [JuicyPotato.cpp](JuicyPotato/JuicyPotato.cpp) | Definições de compilação e implementação principal. |
| Módulos internos | [JuicyPotato/](JuicyPotato/) | Componentes de suporte, incluindo `IStorageTrigger`, `LocalNegotiator` e `BlockingQueue`. |
| Executável com nome x64 | [Release/x64/JuicyPotatox64.exe](Release/x64/JuicyPotatox64.exe) | Artefato binário armazenado no repositório. |
| Executável com nome x86 | [Release/x64/JuicyPotatox86.exe](Release/x64/JuicyPotatox86.exe) | Segundo artefato binário, também localizado em `Release/x64/`. |
| Artefatos de desenvolvimento | [JuicyPotato/x64/Release/](JuicyPotato/x64/Release/), [Release/x64/](Release/x64/) e `JuicyPotato.sdf` | Objetos, símbolos, logs e dados do ambiente de desenvolvimento. |
| Licença | [LICENSE.txt](LICENSE.txt) | Texto da Unlicense. |

Os nomes dos arquivos indicam as variantes pretendidas. A arquitetura efetiva, a versão e a correspondência dos executáveis com o código-fonte não estão comprovadas apenas por esses nomes.

## Modo de uso

O uso descrito nesta seção é a **consulta e análise estática do repositório**. O objetivo é localizar os componentes, entender as configurações declaradas e registrar o que pode ser confirmado a partir dos arquivos.

1. **Localize a implementação.** Abra [JuicyPotato.cpp](JuicyPotato/JuicyPotato.cpp) para identificar a fonte principal e consulte [JuicyPotato/](JuicyPotato/) para relacionar os módulos auxiliares ao projeto.
2. **Leia a configuração como texto.** Em [JuicyPotato.vcxproj](JuicyPotato/JuicyPotato.vcxproj), confira os grupos de configuração, as plataformas, o SDK e os toolsets declarados. Compare essas informações com a seção de dependências deste README.
3. **Identifique os artefatos.** Consulte [Release/x64/](Release/x64/) e [JuicyPotato/x64/Release/](JuicyPotato/x64/Release/) para distinguir executáveis, objetos, símbolos e logs. Registre o caminho completo de cada item; os dois executáveis estão na mesma pasta, apesar dos nomes diferentes.
4. **Interprete as versões separadamente.** A constante `VERSION` descreve a fonte. Os nomes dos executáveis e a pasta em que estão não confirmam sua versão, arquitetura efetiva ou equivalência ao código.
5. **Mantenha a análise rastreável.** Associe cada observação ao arquivo e ao commit consultados. Ao registrar o inventário, diferencie informações declaradas no projeto, arquivos presentes e propriedades ainda não verificadas.

O resultado dessa consulta é um mapa dos componentes e de suas dependências declaradas. A seção **Versão e estado desta cópia** reúne os pontos que permanecem sem comprovação ou precisam de documentação adicional.

## Tecnologias e dependências declaradas

As informações abaixo refletem os arquivos de projeto e os cabeçalhos da fonte.

| Item | Declaração presente |
| --- | --- |
| Linguagem | C++ com APIs nativas do Windows. |
| Sistema de projeto | Visual C++ / MSBuild, com solução `.sln` e projeto `.vcxproj`. |
| Windows SDK | `10.0.22621.0` em `WindowsTargetPlatformVersion`. |
| Toolsets | `v141` em Debug/Win32; `v140` nas demais configurações declaradas. |
| Plataformas de projeto | Win32 e x64, com configurações Debug e Release. |
| Bibliotecas nativas referenciadas | `secur32`, `Ws2_32`, `Mswsock`, `AdvApi32` e `userenv`. |

Os requisitos acima descrevem a configuração armazenada. O repositório não apresenta uma matriz de ambientes com compilação e funcionamento verificados.

## Organização e artefatos

A implementação principal está em `JuicyPotato/`. Os módulos auxiliares integram o mesmo projeto; não constituem ferramentas autônomas.

A interface principal é local, com interação por linha de comando e mensagens em console. O comportamento depende das APIs do Windows e da configuração do sistema.

Além das fontes, esta cópia mantém arquivos intermediários como `.obj`, `.pch`, `.pdb`, `.iobj`, `.ipdb`, logs e o banco `.sdf` do ambiente de desenvolvimento. Esses arquivos devem ser distinguidos dos dois executáveis finais listados acima.

## Versão e estado desta cópia

A fonte principal contém a constante `VERSION` com valor `0.2`. Esse valor identifica a declaração no código e não confirma a versão dos binários armazenados.

Pontos relevantes para a manutenção:

- Os executáveis nomeados x64 e x86 estão na mesma pasta `Release/x64/`.
- As configurações de projeto utilizam toolsets diferentes.
- O projeto referencia `JuicyPotato/ReadMe.txt`, mas esse arquivo não está presente; a documentação disponível é este `README.md`.
- A árvore atual não contém suíte de testes automatizados nem workflow de integração contínua.
- Não há registro documental de equivalência entre cada executável e o commit que o produziu.

## Origem e créditos

Esta cópia não possui uma referência explícita a um upstream nem uma descrição das alterações locais. O fato de o repositório estar hospedado nesta conta não atribui autoria original ao seu mantenedor.

Os créditos existentes no código e o texto de licença devem ser preservados. A identificação da origem e do histórico desta cópia permanece uma informação a complementar.

## Licença

O arquivo [LICENSE.txt](LICENSE.txt) contém a **Unlicense**. Consulte o texto completo para as condições aplicáveis.

