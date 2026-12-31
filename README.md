# Guia Educacional PS5 (`ps5_desbloqueado_guiaeducacional`)

> **Aviso Legal e Educacional:** Este repositório tem caráter **estritamente informativo e educacional**. Nenhum arquivo binário, ELF, firmware ou material protegido por direitos autorais é hospedado aqui. O objetivo é documentar ferramentas, conceitos de homebrew e boas práticas de segurança para estudo e preservação de hardware.

---

## 📋 Pré-requisitos e Cuidados Iniciais

Antes de testar qualquer recurso ou payload, recomenda-se:

* **Bloqueio de atualizações:** Configurar DNS apropriado (ex.: DNS do Al Azif ou similar) e desativar downloads automáticos no console para evitar atualização acidental de firmware.
* **Verificação de compatibilidade:** Conferir sempre se a versão do payload/homebrew é compatível com o firmware do seu console (**14.42**) antes da execução.
* **Rede local (LAN/Wi-Fi):** Manter o PS5 e o computador na mesma rede para envio de arquivos, payloads (`.elf`) e acesso via FTP.
* **Backup:** Fazer cópia de segurança dos saves e configurações importantes antes de realizar alterações.

---

## ⚙️ 1. Payloads e Ferramentas de Sistema (ELFs)

Esses recursos são executados em tempo real para carregar funções adicionais e permitir a comunicação com o console:

| Ferramenta / Payload | Função Principal | Repositório Oficial (GitHub) |
| :--- | :--- | :--- |
| **`kstuff-ng` (EchoStretch)** | Repositório principal de patches de kernel/FPKG (`kstuff.elf` para 1.00–13.60 e `kstuff-14xx.elf` para 14.00–14.42 na v1.06). | [EchoStretch/kstuff-ng](https://github.com/EchoStretch/kstuff-ng) |
| **`kstuff-ng-14.xx` (Fenix46 / ElKerninoStuff)** | Versão experimental focada especificamente nos firmwares **14.00–14.42** (ex.: ElKerninoStuff 0.1.3). | [Fenix46/kstuff-ng-14.xx](https://github.com/Fenix46/kstuff-ng-14.xx) |
| **ELF Loader (`elfldr`)** | Permite carregar e executar outros payloads (`.elf`) enviados pela rede. | *(Inserir link do `ps5-payload-dev/elfldr`)* |
| **Autoloader** | Automatiza o carregamento sequencial de payloads escolhidos pelo usuário ao iniciar o desbloqueio. | *(Inserir link oficial do Autoloader escolhido)* |
| **etaHEN** | Conjunto "tudo-em-um" (All-in-One) que reúne servidor FTP, Toolbox, suporte a cheats, depuração e outras utilidades. | [LightningMods/etaHEN](https://github.com/LightningMods/etaHEN) |
| **FTPSRV / Servidor FTP** | Libera acesso aos diretórios do sistema do PS5 para transferir arquivos entre PC e console. | *(Inserir link do `ps5-payload-dev/ftpsrv`)* |
| **WebSrv (`websrv`)** | Hospeda um servidor web local dentro do console para acesso rápido a recursos e aplicativos. | *(Inserir link do `ps5-payload-dev/websrv`)* |
| **PS5 Debug / klog** | Ferramentas voltadas para desenvolvedores e entusiastas que desejam depurar processos e ler logs do sistema. | *(Inserir link oficial)* |

### ⚖️ Comparativo: `EchoStretch/kstuff-ng` vs. `Fenix46/kstuff-ng-14.xx`

Ambos têm o objetivo de aplicar patches de kernel e habilitar suporte a FPKGs no PS5, mas atendem a perfis e estágios de desenvolvimento diferentes:

| Característica | `EchoStretch/kstuff-ng` | `Fenix46/kstuff-ng-14.xx` (ElKerninoStuff) |
| :--- | :--- | :--- |
| **Repositório** | [EchoStretch/kstuff-ng](https://github.com/EchoStretch/kstuff-ng) | [Fenix46/kstuff-ng-14.xx](https://github.com/Fenix46/kstuff-ng-14.xx) |
| **Foco Principal** | Repositório principal (estável/amplo) | Fork experimental focado na série 14.xx |
| **Firmwares Suportados** | **1.00 – 13.60** (`kstuff.elf`) e **14.00 – 14.42** (`kstuff-14xx.elf`) | **14.00 – 14.42** (específico para esta faixa) |
| **Versão de Referência** | v1.06 (com suporte unificado) | ElKerninoStuff 0.1.3 |
| **Quando Usar** | Recomendado como primeira opção para maior estabilidade geral e padronização entre versões. | Indicado para testes em **14.42** caso a versão principal apresente instabilidade ou falhas específicas. |
| **Verificação no Console** | Aguardar mensagem de confirmação no log/notificação de sucesso do patch. | Aguardar a mensagem `FPKG patch installed successfully` e evitar o uso do Modo de Repouso durante testes. |

---

## 🔄 2. Ordem de Carregamento e Verificação (Firmware 14.42)

No firmware **14.42**, a sequência de envio dos payloads influencia diretamente a estabilidade do sistema. Siga esta ordem recomendada:

1. **Exploit de Entrada:** Execute o ponto de entrada configurado no console (ex.: WebKit, Y2JB ou BD-JB) para liberar a execução de código.
2. **Carregador de Payloads (`elfldr`):** Garanta que o ELF Loader esteja ativo na rede local para receber os arquivos `.elf` enviados pelo computador.
3. **Patch de Kernel / FPKG (`kstuff`):** Envie o payload compatível com o firmware **14.42** — **`kstuff-14xx.elf`** (`EchoStretch/kstuff-ng` v1.06) **ou** a build experimental **`ElKerninoStuff 0.1.3`** (`Fenix46/kstuff-ng-14.xx`).
   > *Nota:* Envie **apenas um** dos dois; não carregue ambas as versões na mesma sessão.
4. **Pacote de Utilidades (`etaHEN` ou `ftpsrv` / `websrv`):** Após a confirmação do patch de kernel, carregue o `etaHEN` (se desejar Toolbox, FTP e recursos integrados) ou os servidores individuais conforme a necessidade.

### ✅ Como verificar se o patch funcionou

* **Confirmação na tela / log:** Aguarde a notificação ou a mensagem de log **`FPKG patch installed successfully`**, indicando que o patch foi aplicado corretamente no kernel.
* **Cuidado com o Modo de Repouso:** Durante os testes no firmware **14.42** (especialmente ao usar a build experimental `ElKerninoStuff`), evite colocar o console em Modo de Repouso para prevenir travamentos ou *kernel panic*. Caso precise desligar, faça o desligamento completo.

---

## 📦 3. Programas e Homebrews Instaláveis

Aplicativos que podem ser instalados diretamente no console para gerenciamento, utilidades e emulação:

* **Itemzflow:** Gerenciador de jogos, aplicativos e backups, além de oferecer atalhos para recursos do sistema. — [LightningMods/Itemzflow](https://github.com/LightningMods/Itemzflow)
* **PS5-Xplorer:** Gerenciador de arquivos direto no console (copiar, mover, renomear e excluir arquivos via controle). — *(Inserir link oficial do desenvolvedor Lapy)*
* **etaHEN Toolbox:** Menu integrado às configurações do console para ativar/desativar recursos do etaHEN, cheats e monitoramento. — [LightningMods/etaHEN](https://github.com/LightningMods/etaHEN)
* **RetroArch (PS5 Port):** Plataforma de emulação multi-sistema (suporte depende da versão/build disponível para o seu firmware). — *(Inserir link da build/fork utilizada)*
* **PS5-Upload / Ferramentas de Envio Remoto:** Utilitários para computador (Windows/Linux/Mac) que facilitam o envio de pacotes e payloads pela rede local (ex.: DirectPackageInstaller, NetCat GUI). — *(Inserir link oficial)*
* **Gerenciadores de Cheats / Plugins:** Ferramentas para carregar patches de 60fps ou trapaças offline em jogos compatíveis. — *(Inserir link oficial)*

---

## 🧭 4. Boas Práticas ao Documentar Recursos

Para manter este guia confiável e organizado:

1. **Sempre atribua os créditos:** Indique o autor e o link do repositório oficial no GitHub de cada ELF ou homebrew.
2. **Informe a versão do firmware:** Nem todo ELF funciona em todas as versões — mantenha uma coluna ou tag de compatibilidade.
3. **Compare versões:** Quando houver atualização de um payload (ex.: nova release do `kstuff-ng` ou `etaHEN`), registre o que mudou e se há correções de estabilidade.

---

## 📄 Licença e Contribuições

Contribuições com correções de documentação, organização e novos links oficiais são bem-vindas via *Pull Request*. Este projeto é apenas um guia de referência e não se responsabiliza pelo uso indevido das ferramentas listadas.
