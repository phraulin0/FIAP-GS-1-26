# Ferramenta Suspeita

## Informações do Desafio

**Nome:** Ferramenta Suspeita  

**Objetivo:**  
Analisar registros de um sistema Linux comprometido e identificar qual ferramenta de análise de vulnerabilidades foi instalada.

**Data da Resolução:**  
29/05/2026  

---

## Arquivos Recebidos

- linux.zip

---

## Hipóteses Iniciais

Ao analisar o enunciado, foi identificado que seria necessário realizar uma investigação forense em logs de sistema.

Suspeita inicial:
- Identificação de instalações de pacotes  
- Análise de logs relacionados ao gerenciador de pacotes (apt/dpkg)  
- Busca por ferramentas conhecidas de análise de vulnerabilidades  

---

## Comandos Utilizados

### Extração do arquivo

    unzip linux.zip

---

### Listagem da estrutura

    ls Linux

---

### Filtragem de instalações no log dpkg

    grep " install " Linux/dpkg.log

---

### Extração dos nomes dos pacotes instalados

    grep " install " Linux/dpkg.log | awk '{print $4}'

---

### Remoção de duplicados e organização

    grep " install " Linux/dpkg.log | awk '{print $4}' | sort -u

---

## Descobertas

### Descoberta 1

O diretório extraído continha diversos arquivos de log característicos de sistemas Linux.

---

### Descoberta 2

O arquivo `dpkg.log` registrava detalhadamente a instalação de pacotes no sistema.

---

### Descoberta 3

A filtragem das entradas com "install" gerou uma lista extensa de pacotes instalados, incluindo bibliotecas do sistema, dependências e ferramentas comuns.

---

### Descoberta 4

Após a extração e organização dos nomes dos pacotes, foi possível analisar a lista de forma mais clara e eliminar ruídos.

---

### Descoberta 5

Entre os pacotes listados, o programa:

    nessus

se destacou por ser uma ferramenta conhecida de análise de vulnerabilidades.

---

## Raciocínio Utilizado

1. Identificação da necessidade de análise forense  
2. Localização de logs relevantes de instalação (`dpkg.log`)  
3. Filtragem das entradas de instalação  
4. Extração dos nomes dos pacotes instalados  
5. Remoção de duplicidades para melhor visualização  
6. Análise dos nomes dos pacotes  
7. Identificação de ferramenta de segurança fora do padrão comum  
8. Correlação com o enunciado do desafio  

---

## Flag

```text
FIAP{nessus}
