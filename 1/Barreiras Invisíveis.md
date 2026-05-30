# 🧩 Desafio: Barreiras Invisíveis

## Informações do Desafio

Nome: Barreiras Invisíveis  
Objetivo: Identificar qual porta foi bloqueada por um script de firewall  
Data da Resolução: 29/05/2026  

---

## Arquivos Recebidos

- fw

---

## Hipóteses Iniciais

Ao identificar o arquivo, foi observado que o mesmo estava compactado.

Suspeita inicial:
- Arquivo compactado (gzip)  
- Possível estrutura contendo múltiplos arquivos  

---

## Comandos Utilizados

### Identificação do arquivo

    file fw

Resultado:

    gzip compressed data, from Unix

---

### Descompressão do arquivo

    gzip -d fw -c > fw_extract

---

### Verificação do arquivo extraído

    file fw_extract

Resultado:

    POSIX tar archive (GNU)

---

### Extração do conteúdo TAR

    tar -xvf fw_extract

---

### Localização do script

    find . -name "install.sh"

---

### Análise do script

    cd rk
    cat install.sh

---

### Busca por regras de firewall

    grep -i iptables install.sh

---

## Descobertas

Descoberta 1  
O arquivo inicial estava compactado no formato gzip.

Descoberta 2  
Após a descompressão, foi identificado um arquivo TAR contendo múltiplos arquivos.

Descoberta 3  
Foi localizado o script install.sh dentro da estrutura extraída.

Descoberta 4  
O script continha comandos relacionados à configuração de firewall.

Descoberta 5  
Foi identificada a seguinte regra:

    iptables -I OUTPUT 1 -p tcp --dport 45295 -j DROP

---

## Raciocínio Utilizado

1. Identificação do tipo de arquivo  
2. Descompressão do conteúdo  
3. Verificação do novo formato  
4. Extração dos arquivos  
5. Localização do script  
6. Análise do conteúdo  
7. Identificação da regra de firewall  
8. Determinação da porta bloqueada  

---

## Flag

FIAP{45295}

---

## Prints Necessários

- [ ] file fw  
- [ ] gzip -d fw -c > fw_extract  
- [ ] file fw_extract  
- [ ] tar -xvf fw_extract  
- [ ] Estrutura de arquivos  
- [ ] find install.sh  
- [ ] Conteúdo do script  
- [ ] grep iptables  
- [ ] Linha do firewall  
- [ ] Flag obtida  

---

## Resumo para Relatório

O arquivo fornecido estava compactado no formato gzip. Após a descompressão, foi obtido um arquivo TAR contendo diversos arquivos. Durante a análise, foi localizado um script responsável por configurações do sistema. A inspeção do script revelou comandos de firewall utilizando iptables, incluindo uma regra que bloqueava conexões para a porta 45295. A partir dessa análise, foi possível identificar a porta bloqueada e obter a flag.