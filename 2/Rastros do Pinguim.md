# Rastros do Pinguim

## Informações do Desafio

**Nome:** Rastros do Pinguim

**Objetivo:**
Analisar o arquivo fornecido e identificar a flag.

**Data da Resolução:**
29/05/2026

---

## Arquivos Recebidos

- code

---

## Hipóteses Iniciais

Ao visualizar o conteúdo do arquivo, foi observado um conjunto extenso de caracteres contendo apenas números e letras de A-F.

Suspeita inicial:
- Hexadecimal

---

## Comandos Utilizados

### Identificação do arquivo

```bash
file code
```

Resultado:

```text
ASCII text
```

### Visualização do conteúdo

```bash
cat code
```

### Conversão de hexadecimal

```bash
xxd -r -p code
```

### Decodificação Base64

```bash
echo "RklBUFtiYXNofQ==" | base64 -d
```

---

## Descobertas

### Descoberta 1

O arquivo estava codificado em hexadecimal.

### Descoberta 2

Após a conversão foi identificado um script Bash.

### Descoberta 3

O script reconstruía uma string utilizando substrings.

### Descoberta 4

A string reconstruída estava codificada em Base64.

---

## Raciocínio Utilizado

1. Identificação do tipo de arquivo.
2. Análise do conteúdo.
3. Conversão do hexadecimal para texto.
4. Análise do script Bash.
5. Reconstrução da string.
6. Decodificação Base64.
7. Obtenção da flag.

---

## Flag

```text
FIAP{bash}
```

---

## Prints Necessários

- [ ] file code
- [ ] cat code
- [ ] xxd -r -p code
- [ ] Script Bash exibido
- [ ] Decodificação Base64
- [ ] Flag obtida

---

## Resumo para Relatório

O arquivo fornecido continha dados codificados em hexadecimal. Após a conversão utilizando a ferramenta xxd, foi identificado um script Bash responsável por reconstruir uma string codificada em Base64. A análise do código permitiu compreender o processo de montagem da string e sua posterior decodificação, resultando na obtenção da flag do desafio.