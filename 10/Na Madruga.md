# Na Madruga

## Informações do Desafio

**Nome:** Na Madruga  

**Objetivo:**  
Identificar o primeiro endereço IP que tentou realizar uma autenticação falha entre 03:00:00 e 03:59:59 do dia 22/04/2025.

**Data da Resolução:**  
29/05/2026  

---

## Arquivos Recebidos

- auth.log

---

## Hipóteses Iniciais

Ao analisar o enunciado, foi identificado que seria necessário realizar a análise de logs de autenticação de um sistema Linux.

Suspeita inicial:
- Buscar tentativas de login falhas  
- Filtrar por horário específico (03:00 – 03:59)  
- Identificar o primeiro IP envolvido  

---

## Comandos Utilizados

### Visualização do arquivo

    cat auth.log

---

### Filtragem por horário

    grep "Apr 22 03:" auth.log

---

### Filtragem por tentativas de falha

    grep "Apr 22 03:" auth.log | grep -i "failed"

---

### Filtragem mais abrangente

    grep "Apr 22 03:" auth.log | grep -iE "fail|invalid|failure"

---

### Extração do primeiro resultado (ordem do log)

    grep "Apr 22 03:" auth.log | grep -iE "fail|invalid|failure" | head -n 1

---

## Descobertas

### Descoberta 1

O arquivo continha logs de autenticação do serviço SSH, incluindo tentativas de login bem-sucedidas e mal-sucedidas.

---

### Descoberta 2

Foi identificado o padrão de falha:

    Failed password for ...

---

### Descoberta 3

A filtragem por horário permitiu isolar apenas eventos ocorridos entre 03:00 e 03:59 do dia 22 de abril.

---

### Descoberta 4

Observou-se que o log está organizado em ordem decrescente (mais recente primeiro).

---

### Descoberta 5

Ao selecionar a primeira ocorrência de falha no log filtrado, foi identificado o seguinte registro:

    Failed password ... from 10.0.0.190

---

## Raciocínio Utilizado

1. Identificação do tipo de arquivo (log de autenticação Linux)  
2. Filtragem das entradas pelo horário especificado  
3. Identificação de padrões de falha de login  
4. Verificação da ordem dos registros no log  
5. Seleção da primeira ocorrência conforme exibida no arquivo  
6. Extração do endereço IP correspondente  

---

## Flag

```text
FIAP{10.0.0.190}