# Quebra de Sub-rede

## Informações do Desafio

**Nome:** Quebra de Sub-rede  

**Objetivo:**  
Determinar o primeiro endereço válido para hosts em uma sub-rede especificada em um arquivo de configuração.

**Data da Resolução:**  
29/05/2026  

---

## Arquivos Recebidos

- net.txt  

---

## Informações Extraídas

Conteúdo relevante do arquivo:

ip_address: 192.168.15.100  
subnet_mask: 255.255.255.192  

---

## Hipóteses Iniciais

- A máscara deveria ser convertida para CIDR.
- Era necessário identificar a sub-rede correspondente ao IP fornecido.
- O objetivo final era calcular o primeiro IP válido (HostMin).

---

## Metodologia Utilizada

### 1. Conversão da máscara

Máscara:

255.255.255.192 → /26  

---

### 2. Identificação do tamanho da sub-rede

/26 → blocos de 64 endereços IP  

---

### 3. Divisão dos blocos

Sub-redes possíveis:

- 192.168.15.0 – 63  
- 192.168.15.64 – 127 ✅  
- 192.168.15.128 – 191  
- 192.168.15.192 – 255  

---

### 4. Localização do IP fornecido

IP analisado:

192.168.15.100  

Este IP pertence ao bloco:

192.168.15.64 – 127  

---

### 5. Identificação da rede

Rede correspondente:

192.168.15.64  

---

### 6. Cálculo do primeiro host

Regra:

Primeiro host = endereço de rede + 1  

Resultado:

192.168.15.65  

---

## Validação com Ferramenta

Comando utilizado:

ipcalc 192.168.15.100/26  

Saída relevante:

Network: 192.168.15.64  
HostMin: 192.168.15.65  

---

## Descobertas

- A máscara /26 divide a rede em blocos de 64 IPs.  
- O IP analisado não representa a rede, mas um host dentro dela.  
- O primeiro endereço válido sempre é o endereço da rede + 1.  

---

## Raciocínio Utilizado

1. Identificação do IP e máscara  
2. Conversão para CIDR  
3. Determinação do tamanho do bloco  
4. Localização da sub-rede correta  
5. Identificação do endereço de rede  
6. Cálculo do primeiro IP utilizável  
7. Validação com ipcalc  

---

## Flag

FIAP{192.168.15.65}

---

## Prints Necessários

- Conteúdo do arquivo net.txt  
- Cálculo dos blocos de rede  
- Identificação da sub-rede  
- Uso do comando ipcalc  
- Resultado com HostMin  
- Flag final  

---

## Resumo

O desafio consistiu em identificar a sub-rede relacionada a um IP fornecido e calcular o primeiro endereço válido para hosts. Após converter a máscara para CIDR (/26), foram determinados os blocos de 64 IPs. O IP 192.168.15.100 foi identificado como pertencente à sub-rede iniciando em 192.168.15.64. A partir disso, aplicando a regra de que o primeiro host é o endereço da rede somado de 1, chegou-se ao resultado final de 192.168.15.65.
``