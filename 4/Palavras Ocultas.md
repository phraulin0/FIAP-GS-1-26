# Palavras Ocultas

## Informações do Desafio

**Nome:** Palavras Ocultas  

**Objetivo:**  
Reconstruir o conteúdo original de um arquivo previamente codificado, remover palavras duplicadas e identificar qual palavra aparece na linha 100.

**Data da Resolução:**  
29/05/2026  

---

## Arquivos Recebidos

- of

---

## Hipóteses Iniciais

Ao analisar o enunciado, foi identificado que o conteúdo do arquivo estava previamente codificado.

Suspeita inicial:
- Necessidade de decodificação  
- Possível uso de Base64 ou outro método simples de codificação  
- Após decodificação, aplicação de filtros semelhantes ao desafio anterior  

---

## Comandos Utilizados

### Identificação do arquivo

    file of

---

### Visualização do conteúdo

    cat of

---

### Decodificação do conteúdo

    cat of | base64 -d > decoded.txt

---

### Verificação do arquivo decodificado

    file decoded.txt

---

### Remoção de duplicados e ordenação

    sort -u decoded.txt

---

### Contagem de palavras únicas

    sort -u decoded.txt | wc -l

---

### Extração da linha 100

    sort -u decoded.txt | sed -n '100p'

---

## Descobertas

### Descoberta 1

O conteúdo do arquivo estava codificado, sendo necessária uma etapa de decodificação.

---

### Descoberta 2

Após a decodificação, foi obtido um arquivo contendo palavras embaralhadas e repetidas.

---

### Descoberta 3

A aplicação do comando `sort -u` permitiu organizar os dados e remover duplicações.

---

### Descoberta 4

Após o processamento, foi possível extrair a linha 100 da lista de palavras únicas.

---

### Descoberta 5

A palavra encontrada na linha 100 foi:

    hackudo

---

## Raciocínio Utilizado

1. Identificação do tipo do arquivo  
2. Análise do conteúdo codificado  
3. Decodificação do conteúdo  
4. Organização dos dados  
5. Remoção de duplicidades  
6. Contagem das palavras  
7. Extração da linha solicitada  
8. Identificação da palavra final  

---

## Flag

```text
FIAP{hackudo}