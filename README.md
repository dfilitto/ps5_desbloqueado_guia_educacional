# PS5 Desbloqueado — Guia Educacional

> **Aviso Legal e Finalidade Educacional**  
> Este repositório tem caráter **exclusivamente informativo e educacional**, voltado para o estudo da arquitetura, segurança, homebrew e preservação de software no PlayStation 5.  
> **Nenhum arquivo binário, payload, ROM, firmware ou ferramenta de terceiros é hospedado aqui.** Todo o conteúdo limita-se à documentação, explicação técnica e links para os projetos oficiais mantidos pelos seus respectivos desenvolvedores.

---

## Sobre este Projeto

O objetivo deste guia é organizar e explicar de forma clara como funciona o ecossistema de homebrew do PlayStation 5, reunindo:
* O papel de cada ferramenta e payload.
* A compatibilidade por versão de firmware (com foco na versão **14.42**).
* A ordem lógica de execução e boas práticas.
* Links diretos para as fontes oficiais no GitHub e comunidades responsáveis.

---

## Pré-requisitos e Conceitos Básicos

Antes de acompanhar qualquer material técnico, é importante entender alguns termos comuns da cena:

* **Firmware:** A versão do sistema operacional do console. As ferramentas dependem estritamente da compatibilidade com a versão instalada.
* **Entry Point (Vetor de Entrada):** O método utilizado para iniciar o ambiente de execução (ex.: WebKit, Y2JB, BD-JB).
* **ELF / Payload:** Pequenos programas compilados que são carregados na memória do console após o vetor de entrada para habilitar funcionalidades de homebrew.
* **kstuff:** Payload responsável por patches essenciais em nível de kernel para compatibilidade e execução de aplicativos/pacotes em ambiente de pesquisa.

---

## Guia de Referência — Firmware 14.42

Para a versão **14.42**, o fluxo costuma seguir a separação entre **Vetor de Entrada** e **Payloads de Execução**.

### 1. Vetor de Entrada (Entry Point)
É o ponto de partida para carregar os arquivos na memória:
* **WebKit / Y2JB / BD-JB:** Métodos utilizados dependendo da disponibilidade de acesso ao navegador, aplicativos ou disco Blu-ray.

### 2. Ferramentas e Payloads Principais
Abaixo está o papel de cada componente utilizado no ambiente:

| Ferramenta / Payload | Função Principal | Observações |
| :--- | :--- | :--- |
| **EchoStretch / kstuff-ng** | Repositório principal de patches (`kstuff-14xx.elf` para 14.00–14.42). | Versão consolidada para a faixa 14.xx. |
| **Fenix46 / kstuff-ng-14.xx** | Versão experimental focada em 14.00–14.42 (ex.: ElKerninoStuff). | Acompanhar issues/releases para estabilidade. |
| **Autoloader / ELF Loader** | Auxilia no carregamento automático ou manual de arquivos `.elf`. | Facilita a organização da ordem de execução. |
| **Ferramenta X (Placeholder)** | *(Descreva a função específica aqui)* | *(Ex.: Compatível com 14.42)* |

### 3. Ordem Recomendada de Carregamento
1. Iniciar o **Vetor de Entrada** compatível com a versão 14.42.
2. Carregar o **ELF Loader / Autoloader**.
3. Enviar o payload principal de ambiente (**kstuff-14xx**).
4. Verificar no log ou notificação na tela a confirmação de carregamento antes de abrir qualquer homebrew.

---

## Links Oficiais e Fontes de Pesquisa

Sempre busque os arquivos diretamente nos repositórios originais para garantir integridade, atualizações e créditos aos criadores:

* **kstuff-ng (EchoStretch):** `https://github.com/EchoStretch/kstuff-ng`
* **kstuff-ng-14.xx (Fenix46):** `https://github.com/Fenix46/kstuff-ng-14.xx`
* **Outros projetos e comunidades:** *(Adicione aqui os links oficiais de ShadowMod, NexGen, El Niño, WebKit, etc.)*

---

## Boas Práticas e Cuidados

* **Evite o Modo de Repouso (Rest Mode)** durante testes com payloads experimentais na 14.42, pois isso pode causar instabilidade ou kernel panic.
* **Desative atualizações automáticas** no console se o objetivo for manter a versão atual para estudo.
* **Verifique a procedência:** Nunca execute arquivos `.elf` ou pacotes de fontes desconhecidas. Dê preferência sempre às *releases* oficiais no GitHub.
* **Limpeza de ambiente:** Caso precise remover caches antigos de WebKit, limpe os cookies/cache do navegador ou remova os arquivos temporários nas pastas correspondentes via FTP.

---

## Como Contribuir

Encontrou alguma documentação desatualizada ou quer sugerir uma explicação melhor para alguma ferramenta?
1. Faça um **Fork** deste repositório.
2. Crie uma branch para sua melhoria (`git checkout -b docs/melhoria`).
3. Envie um **Pull Request** descrevendo a alteração.

*(Nota: Pull Requests contendo arquivos binários ou links para conteúdo protegido por direitos autorais serão recusados.)*

---

## Licença e Créditos

* A documentação escrita neste repositório está disponível apenas para fins de estudo.
* Todos os créditos das ferramentas, exploits e payloads citados pertencem aos seus respectivos autores e desenvolvedores.
* 
