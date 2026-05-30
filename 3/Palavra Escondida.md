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
- Aplicação de filtros para remoção de duplicados  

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

Após a decodificação, foi obtido um arquivo com palavras embaralhadas e repetidas.

---

### Descoberta 3

O uso de `sort -u` permitiu organizar os dados e eliminar duplicações.

---

### Descoberta 4

A lista resultante possibilitou a identificação da linha 100 conforme solicitado.

---

### Descoberta 5

A palavra identificada na linha 100 foi:

    debian

---

## Raciocínio Utilizado

1. Identificação do tipo do arquivo  
2. Análise do conteúdo codificado  
3. Decodificação dos dados  
4. Organização das palavras  
5. Remoção de duplicidades  
6. Contagem das palavras únicas  
7. Extração da linha solicitada  
8. Identificação da palavra final  

---

## Flag

```text
FIAP{debian}