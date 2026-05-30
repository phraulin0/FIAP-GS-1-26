# Desafio de Filtro de Palavras

## Informações do Desafio

**Nome:** Desafio de Filtro de Palavras  

**Objetivo:**  
Identificar qual palavra aparece exatamente 50 vezes em um arquivo contendo dados codificados.

**Data da Resolução:**  
29/05/2026  

---

## Arquivos Recebidos

- desafio_filtro.txt

---

## Hipóteses Iniciais

Ao analisar o enunciado, foi identificado que o arquivo fornecido estava em formato Base64 e que seria necessário realizar:

- Decodificação do conteúdo  
- Tratamento de dados textuais  
- Contagem de frequência de palavras  

Inicialmente, considerou-se que as palavras estariam separadas por delimitadores como espaço ou quebra de linha.

---

## Comandos Utilizados

### Decodificação do arquivo

    base64 -d desafio_filtro.txt > decoded.txt

---

### Visualização do conteúdo

    head decoded.txt

---

### Extração de palavras usando expressões regulares

    grep -oE '(reverse|inject|monitor|intrusion|dump|scan|access|gateway|encryption|keylogger|alert|malware|proxy|password|enumeration|incident|root|payload|spoofing|firewall|hash|backdoor|forensics|obfuscation|token|threat|bypass|explorer|socket|shell|phishing|vpn|attack|network|uptime|breach|exploit|hardcore)' decoded.txt > words.txt

---

### Validação da extração

    head words.txt

---

### Contagem de frequência das palavras

    sort words.txt | uniq -c | sort -n

---

## Descobertas

### Descoberta 1

Após a decodificação, foi identificado que o conteúdo não possuía separadores entre as palavras, estando completamente concatenado.

---

### Descoberta 2

Foi possível observar manualmente que o texto continha um conjunto limitado de palavras relacionadas à segurança da informação, como:

- intrusion  
- exploit  
- firewall  
- password  
- entre outras  

---

### Descoberta 3

A tentativa inicial de separar palavras utilizando delimitadores tradicionais (espaço, quebra de linha) não funcionou devido à ausência desses caracteres no arquivo.

---

### Descoberta 4

A solução exigiu a utilização de expressões regulares para extrair padrões conhecidos diretamente do fluxo contínuo de caracteres.

---

### Descoberta 5

Durante a análise, foi identificado que a lista inicial de palavras não estava completa, o que resultou em contagens incorretas.

A inclusão da palavra:

    hardcore

foi essencial para garantir a precisão da análise.

---

### Descoberta 6

Após a extração completa das palavras e contagem de frequência, foi possível identificar que a palavra:

    hardcore

aparece exatamente 50 vezes no conjunto de dados.

---

## Raciocínio Utilizado

1. Identificação do uso de codificação Base64  
2. Decodificação do arquivo  
3. Análise manual do conteúdo  
4. Identificação da ausência de delimitadores  
5. Reconhecimento de vocabulário limitado  
6. Construção de expressão regular para extração de palavras  
7. Ajuste da expressão para incluir todos os termos relevantes  
8. Contagem de frequência utilizando ferramentas do Linux  
9. Identificação da ocorrência exata (50 vezes)  
10. Validação do resultado  

---

## Flag

```text
FIAP{hardcore}