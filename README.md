<p align="center">
  <img src="assets/banner.svg" alt="Henrique Giacomel — Ciência da Computação, Desenvolvimento de Software e Infraestrutura de Redes" width="100%" />
</p>

<p align="center">
  <img alt="URI Erechim" src="https://img.shields.io/badge/URI_Erechim-Ci%C3%AAncia_da_Computa%C3%A7%C3%A3o-0f172a?style=flat-square&labelColor=1e293b" />
  <img alt="Localização" src="https://img.shields.io/badge/Erechim%2C_RS-Brasil-0f172a?style=flat-square&labelColor=1e293b" />
  <a href="https://github.com/giacomelh"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-giacomelh-0284c7?style=flat-square&labelColor=0f172a&logo=github&logoColor=white" /></a>
</p>

<p align="center">
  <a href="#sobre-mim">Sobre</a> ·
  <a href="#tecnologias">Tecnologias</a> ·
  <a href="#projetos-em-destaque">Projetos</a> ·
  <a href="#formacao-academica">Formação</a> ·
  <a href="#contato">Contato</a> ·
  <a href="#english-version">English</a>
</p>

---

## Sobre mim

Sou estudante de **Ciência da Computação** na URI (Erechim/RS) e venho consolidando minha formação por meio de projetos práticos e laboratórios técnicos em diferentes áreas da computação:

- **Redes e infraestrutura:** roteamento estático IPv4 e IPv6, segmentação de sub-redes, NAT, firewall, DMZ, proxy reverso e serviços corporativos (DHCP, DNS, HTTP e Samba) em Linux, FreeBSD, MikroTik RouterOS e FRRouting.
- **Desenvolvimento de software:** aplicações desktop e mobile com **C++**, **Java** e **C#** (`JavaFX`, `.NET MAUI` e `SQLite`).
- **Computação gráfica e concorrência:** renderização 3D em tempo real com **OpenGL 4.6** / **GLSL** e algoritmos paralelos em Java com medição empírica de desempenho.

Priorizo entender como os sistemas funcionam por baixo dos panos, manter o código organizado e documentar decisões técnicas de forma reproduzível.

---

## Tecnologias

### Utilizadas em projetos e laboratórios

| Categoria | Tecnologias |
| :--- | :--- |
| **Redes e serviços** | `IPv4 / IPv6`, `DHCP` (`dnsmasq`), `DNS` (`BIND9`), `HTTP / Proxy Reverso` (`Nginx`), `Samba (SMB)`, `nftables` / `iptables` / `pf` |
| **Sistemas e roteamento** | `Linux` (Ubuntu, Alpine), `FreeBSD`, `MikroTik RouterOS`, `FRRouting`, `Windows Server`, `VirtualBox`, `GNS3`, `Docker` |
| **Linguagens** | `C++` (C++20), `Java` (Java 21), `C#`, `GLSL`, `Shell Script` |
| **Frameworks e dados** | `JavaFX 21`, `.NET MAUI 8`, `SQLite` (`sqlite-net-pcl`), `Maven` |
| **Computação gráfica** | `OpenGL 4.6`, `GLFW`, `GLEW`, `GLM`, `Assimp`, `FreeType`, `Dear ImGui`, `stb_image` |
| **Ferramentas** | `Git`, `GitHub`, `Visual Studio`, `IntelliJ IDEA`, `SceneBuilder`, `MSBuild` |

### Em estudo e aprofundamento

- **Redes e infraestrutura:** aprofundamento em roteamento, segurança de perímetro, isolamento de redes e automação de ambientes Linux/BSD.
- **Engenharia de software:** arquitetura de aplicações, modelagem de dados e boas práticas de manutenção.
- **Programação paralela e concorrente:** sincronização de threads, contenção e análise prática de speedup.
- **Computação gráfica:** shaders GLSL, pipelines de renderização e estruturas de dados aplicadas.

---

## Projetos em destaque

| # | Projeto | Foco |
| :---: | :--- | :--- |
| **1** | [ipv4-ipv6-routing-lab](#projeto-1) | Roteamento IPv4/IPv6 e conectividade |
| **2** | [network-services-infrastructure-lab](#projeto-2) | Serviços corporativos, DMZ e firewall |
| **3** | [Conversor-Color](#projeto-3) | Aplicação desktop de espaços de cores |
| **4** | [TDE1-CG](#projeto-4) | Computação gráfica 3D em tempo real |
| **5** | [ppd-ordenacao-paralela](#projeto-5) | Programação paralela e concorrente |
| **6** | [TDE3](#projeto-6) | Aplicação desktop/mobile com SQLite |
| **7** | [relatorio-redes-netmaps](#projeto-7) | Estudo aplicado de protocolos de rede |

### Série de laboratórios de redes (projetos 1 e 2)

Os dois primeiros repositórios formam uma sequência progressiva construída sobre a mesma topologia corporativa virtualizada (matriz em Erechim e filiais em Chapecó, Passo Fundo, Porto Alegre e Foz do Iguaçu):

- **Etapa 1 — [`ipv4-ipv6-routing-lab`](#projeto-1):** estabelece a base de **roteamento IPv4/IPv6 e conectividade** com seis roteadores em cadeia, 13 segmentos de rede, rotas estáticas, NAT na borda e regras de isolamento de redes de visitantes — reproduzida em **VirtualBox** e **GNS3**.
- **Etapa 2 — [`network-services-infrastructure-lab`](#projeto-2):** evolui essa mesma topologia para uma **infraestrutura completa de serviços**, incorporando servidores heterogêneos (Linux, FreeBSD e Windows Server), DHCP com relay, DNS interno, publicação HTTP apenas via proxy reverso em **DMZ**, Samba, **firewall dedicado (`FW-DMZ`)**, NAT e isolamento em camadas.

---

<a id="projeto-1"></a>
### 1. [ipv4-ipv6-routing-lab — Laboratório de Roteamento IPv4 e IPv6](https://github.com/giacomelh/ipv4-ipv6-routing-lab)
Topologia corporativa virtualizada com seis roteadores em cadeia (`R1` a `R6`), rotas estáticas dual-stack (IPv4 e IPv6), NAT na borda e regras de isolamento de redes de visitantes — implementada duas vezes: em **VirtualBox** (14 VMs com MikroTik RouterOS e Ubuntu) e em **GNS3** (contêineres FRRouting e Alpine Linux).

- **Foco:** plano de endereçamento com 13 segmentos IPv4 + IPv6, conectividade fim a fim entre matriz e filiais, interoperabilidade entre 3 plataformas de roteamento e documentação de troubleshooting.
- **Tecnologias:** `MikroTik RouterOS` · `Ubuntu` · `FRRouting` · `Alpine Linux` · `nftables` / `iptables` · `VirtualBox` · `GNS3` · `Docker`

<details>
  <summary>Ver diagrama da topologia do ipv4-ipv6-routing-lab</summary>
  <br />
  <p align="center">
    <img src="https://raw.githubusercontent.com/giacomelh/ipv4-ipv6-routing-lab/main/assets/banner.svg" alt="Topologia de roteamento IPv4 e IPv6 com seis roteadores em cadeia" width="760" />
  </p>
</details>

---

<a id="projeto-2"></a>
### 2. [network-services-infrastructure-lab — Serviços e Infraestrutura de Rede](https://github.com/giacomelh/network-services-infrastructure-lab)
Evolução direta do laboratório anterior sobre a mesma rede de seis roteadores, expandida para **18 VMs** em **4 famílias de sistema operacional** (RouterOS, Linux, FreeBSD e Windows Server com RRAS), integrando serviços essenciais e segurança de perímetro.

- **Foco:** 7 escopos DHCP com relay e reservas por MAC, DNS interno autoritativo/recursivo (`BIND9`), site interno publicado exclusivamente por proxy reverso (`Nginx`) em **DMZ**, compartilhamento de arquivos (`Samba` e `Windows Server`), firewall dedicado (`FW-DMZ`), NAT na borda e isolamento das redes de visitantes verificado em duas baterias de 22 testes de acesso (uma nos clientes visitantes e outra nas LANs corporativas).
- **Tecnologias:** `MikroTik RouterOS` · `Ubuntu` · `FreeBSD` · `Windows Server` · `BIND9` · `Nginx` · `Samba` · `dnsmasq` · `pf` / `nftables` · `VirtualBox`

<details>
  <summary>Ver arquitetura da infraestrutura com DMZ e serviços</summary>
  <br />
  <p align="center">
    <img src="https://raw.githubusercontent.com/giacomelh/network-services-infrastructure-lab/main/assets/banner.svg" alt="Arquitetura de serviços corporativos com DMZ, proxy reverso e firewall dedicado" width="760" />
  </p>
</details>

---

<a id="projeto-3"></a>
### 3. [Conversor-Color — Conversor de Espaços de Cores](https://github.com/giacomelh/Conversor-Color)
Aplicação desktop em JavaFX que converte valores RGB para CMYK, HSV, Escala de Cinza e RGB Normalizado em tempo real, acompanhada de pacote executável standalone para Windows.

- **Foco:** aplicar conceitos de processamento de imagens e modelos cromáticos em uma interface gráfica simples e direta.
- **Tecnologias:** `Java 21` · `JavaFX 21` · `Maven` · `SceneBuilder`

<details>
  <summary>Ver captura de tela do Conversor-Color</summary>
  <br />
  <p align="center">
    <img src="https://raw.githubusercontent.com/giacomelh/Conversor-Color/main/Screenshot.jpg" alt="Interface do Conversor de Espaços de Cores em JavaFX" width="640" />
  </p>
</details>

---

<a id="projeto-4"></a>
### 4. [TDE1-CG — Cenas 3D com OpenGL 4.6](https://github.com/giacomelh/TDE1-CG)
Conjunto de quatro cenas interativas em 3D desenvolvidas em C++ e OpenGL 4.6 sobre o motor `BaseAppOGL`, reunindo modelagem por primitivas, animação, mapeamento de texturas e carregamento de malhas em tempo de execução.

- **Foco:** fundamentos de computação gráfica em tempo real — iluminação de Phong, controle de câmera, atlas de texturas e leitura de arquivos de geometria (`CCasaLoader`).
- **Tecnologias:** `C++20` · `OpenGL 4.6` · `GLSL` · `GLFW` · `GLEW` · `GLM` · `Dear ImGui` · `Visual Studio`

---

<a id="projeto-5"></a>
### 5. [ppd-ordenacao-paralela — Ordenação Paralela em Java](https://github.com/giacomelh/ppd-ordenacao-paralela)
Implementação concorrente de **Bubble Sort** (particionamento por blocos + *k-way merge*) e **Odd-Even Transposition Sort** (sincronização por fases com `CyclicBarrier`), executando simultaneamente e comparando speedup frente à versão sequencial.

- **Foco:** paralelismo com threads em Java, sincronização sem condições de corrida (`AtomicLong`, `CyclicBarrier`, `join`) e medição empírica do custo de sincronização versus ganho de desempenho.
- **Tecnologias:** `Java` · `Threads` · `CyclicBarrier` · `AtomicLong`

---

<a id="projeto-6"></a>
### 6. [TDE3 — Sistema de Gestão de Loja (.NET MAUI + SQLite)](https://github.com/giacomelh/TDE3)
Aplicação em C# e .NET MAUI com persistência local em SQLite para cadastro de clientes, controle de produtos e registro de compras com múltiplos itens.

- **Foco:** arquitetura em camadas (`Model`, `ModelView`, `View`) com validação de regras de negócio no back-end, transações SQLite e atualização automática de estoque em inclusões, edições e exclusões.
- **Tecnologias:** `C#` · `.NET MAUI 8` · `XAML` · `SQLite` (`sqlite-net-pcl`, `SQLiteNetExtensions.Async`)

---

<a id="projeto-7"></a>
### 7. [relatorio-redes-netmaps — Estudo Aplicado de Protocolos de Rede](https://github.com/giacomelh/relatorio-redes-netmaps)
Relatório técnico relacionando fundamentos de redes de computadores — endereçamento IPv4/CIDR, topologias, fibra óptica e protocolos (TCP, HTTP/HTTPS, TLS, DNS, PPPoE, BGP, SNMP) — à arquitetura do sistema NetMaps (Projeto Integrador V).

- **Foco:** documentar com rigor técnico como protocolos e infraestrutura de redes sustentam um sistema de mapeamento para provedores de internet.
- **Tecnologias:** `Redes de Computadores` · `IPv4 / CIDR` · `Protocolos TCP/IP` · `Documentação Técnica`

<details>
  <summary>Ver captura do estudo no NetMaps</summary>
  <br />
  <p align="center">
    <img src="https://raw.githubusercontent.com/giacomelh/relatorio-redes-netmaps/main/img/mapa-rede.png" alt="Mapeamento de rede no sistema NetMaps" width="640" />
  </p>
</details>

---

<a id="formacao-academica"></a>
## Formação acadêmica

**Bacharelado em Ciência da Computação**  
Universidade Regional Integrada do Alto Uruguai e das Missões (URI) — Erechim/RS

---

## Contato

- **GitHub:** [github.com/giacomelh](https://github.com/giacomelh)

---

<a id="english-version"></a>
<details>
  <summary><strong>English version</strong></summary>

  <br />

  ### About me

  I am a **Computer Science** undergraduate at URI (Erechim/RS, Brazil), building my technical foundation through practical projects and academic labs across different areas of computing:

  - **Networking & infrastructure:** static IPv4 and IPv6 routing, subnet segmentation, NAT, firewalls, DMZ, reverse proxy, and enterprise services (DHCP, DNS, HTTP, and Samba) on Linux, FreeBSD, MikroTik RouterOS, and FRRouting.
  - **Software development:** desktop and mobile applications in **C++**, **Java**, and **C#** (`JavaFX`, `.NET MAUI`, and `SQLite`).
  - **Computer graphics & concurrency:** real-time 3D rendering with **OpenGL 4.6** / **GLSL** and parallel algorithms in Java with empirical performance benchmarks.

  I focus on understanding how systems work under the hood, writing clean code, and documenting technical decisions clearly for reproducibility.

  ### Technologies

  **Used in projects and labs**

  - **Networking & Services:** `IPv4 / IPv6`, `DHCP` (`dnsmasq`), `DNS` (`BIND9`), `HTTP / Reverse Proxy` (`Nginx`), `Samba (SMB)`, `nftables` / `iptables` / `pf`
  - **Systems & Routing:** `Linux` (Ubuntu, Alpine), `FreeBSD`, `MikroTik RouterOS`, `FRRouting`, `Windows Server`, `VirtualBox`, `GNS3`, `Docker`
  - **Languages:** `C++` (C++20), `Java` (Java 21), `C#`, `GLSL`, `Shell Script`
  - **Frameworks & Data:** `JavaFX 21`, `.NET MAUI 8`, `SQLite` (`sqlite-net-pcl`), `Maven`
  - **Computer Graphics:** `OpenGL 4.6`, `GLFW`, `GLEW`, `GLM`, `Assimp`, `FreeType`, `Dear ImGui`, `stb_image`
  - **Tools:** `Git`, `GitHub`, `Visual Studio`, `IntelliJ IDEA`, `SceneBuilder`, `MSBuild`

  **Currently studying**

  - **Networking & infrastructure:** deeper routing concepts, perimeter security, network isolation, and Linux/BSD environment automation.
  - **Software engineering:** application architecture, data modeling, and maintainable design practices.
  - **Parallel & concurrent programming:** thread synchronization, contention, and empirical speedup analysis.
  - **Computer graphics:** GLSL shaders, rendering pipelines, and applied data structures.

  ### Featured Projects

  The first two repositories form a progressive networking lab series built on the same virtualized corporate topology: **`ipv4-ipv6-routing-lab`** establishes IPv4/IPv6 static routing, edge NAT, and connectivity across six routers, while **`network-services-infrastructure-lab`** expands that topology with enterprise services (DHCP, DNS, HTTP via reverse proxy in a DMZ, Samba), heterogeneous servers, a dedicated firewall, and layered isolation.

  1. **[ipv4-ipv6-routing-lab](https://github.com/giacomelh/ipv4-ipv6-routing-lab)** — Six-router dual-stack (IPv4/IPv6) static routing lab with 13 segments, edge NAT, and guest-network isolation rules, implemented twice: in VirtualBox (14 VMs with MikroTik RouterOS and Ubuntu) and in GNS3 (FRRouting and Alpine Linux containers).
  2. **[network-services-infrastructure-lab](https://github.com/giacomelh/network-services-infrastructure-lab)** — Evolution of the six-router topology to 18 VMs across 4 OS families (RouterOS, Linux, FreeBSD, and Windows Server with RRAS), adding 7 DHCP scopes with relay and MAC reservations, authoritative/recursive BIND9 DNS, an internal website exposed only through an Nginx reverse proxy in a DMZ, Samba/SMB file sharing, a dedicated firewall (`FW-DMZ`), and layered guest isolation checked across two suites of 22 access tests (one on guest clients and one on corporate LANs).
  3. **[Conversor-Color](https://github.com/giacomelh/Conversor-Color)** — JavaFX 21 desktop application converting RGB values to CMYK, HSV, Grayscale, and Normalized RGB in real time, packaged with a standalone Windows executable.
  4. **[TDE1-CG](https://github.com/giacomelh/TDE1-CG)** — Four interactive 3D scenes built with C++20 and OpenGL 4.6 over `BaseAppOGL`, covering procedural primitives, Phong lighting, texture atlases, animation, and a custom runtime mesh loader (`CCasaLoader`).
  5. **[ppd-ordenacao-paralela](https://github.com/giacomelh/ppd-ordenacao-paralela)** — Concurrent Java implementations of block-partitioned Parallel Bubble Sort (with k-way merge) and Odd-Even Transposition Sort (`CyclicBarrier`), benchmarked against a sequential baseline.
  6. **[TDE3](https://github.com/giacomelh/TDE3)** — Store management application built with C#, .NET MAUI 8, and SQLite featuring layered architecture (`Model`, `ModelView`, `View`), backend validation, transactional multi-item purchases, and automatic stock control.
  7. **[relatorio-redes-netmaps](https://github.com/giacomelh/relatorio-redes-netmaps)** — Applied computer networks technical report mapping IPv4/CIDR, fiber topologies, and core protocols (TCP, HTTP/HTTPS, TLS, DNS, PPPoE, BGP, SNMP) to the NetMaps ISP mapping system.

  ### Education

  **B.S. in Computer Science** — Universidade Regional Integrada do Alto Uruguai e das Missões (URI), Erechim/RS, Brazil.

  ### Contact

  - **GitHub:** [github.com/giacomelh](https://github.com/giacomelh)

</details>
