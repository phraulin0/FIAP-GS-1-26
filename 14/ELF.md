# ELF

## Informações do Desafio

**Nome:** ELF  

**Objetivo:**  
Analisar um arquivo aparentemente inofensivo, interpretar seu conteúdo e identificar a mensagem revelada após sua execução.

**Data da Resolução:**  
29/05/2026  

---

## Arquivos Recebidos

- file

---

## Hipóteses Iniciais

Ao identificar o nome do desafio (ELF) e analisar o arquivo, foi inicialmente considerado que poderia se tratar de um binário executável Linux.

No entanto, ao verificar o tipo do arquivo, foi constatado que se tratava de texto ASCII.

Suspeita inicial:
- Conteúdo codificado  
- Possível uso de hexadecimal  
- Presença de múltiplas camadas de codificação  

---

## Comandos Utilizados

### Identificação do tipo de arquivo

    file file

Resultado:

    ASCII text

---

### Visualização do conteúdo

    cat file

---

### Conversão do hexadecimal

    xxd -r -p file > decode

---

### Verificação do arquivo convertido

    file decode

Resultado:

    Bourne-Again shell script, ASCII text executable

---

### Visualização do script

    cat decode

---

### Decodificação Base64

    echo "YWNjZXNzY29uY2VkaWRv" | base64 -d

---

## Descobertas

### Descoberta 1

O arquivo original continha dados codificados em hexadecimal.

---

### Descoberta 2

Após a conversão utilizando `xxd`, foi revelado um script Bash.

---

### Descoberta 3

O script continha uma string codificada em Base64, sendo decodificada dinamicamente.

---

### Descoberta 4

A string Base64 identificada foi:

    YWNjZXNzY29uY2VkaWRv

---

### Descoberta 5

Após a decodificação, foi obtida a mensagem:

    acessoconcedido

---

## Raciocínio Utilizado

1. Identificação do tipo de arquivo  
2. Análise do conteúdo como texto codificado  
3. Reconhecimento de padrão hexadecimal  
4. Conversão do conteúdo para formato legível  
5. Identificação de script Bash  
6. Análise da lógica do script  
7. Decodificação da string Base64  
8. Extração da mensagem final  

---

## Flag

```text
FIAP{acesso#concedido}