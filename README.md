## Teste
  
**Objetivo:** Validar os campos alterados do cadastro de usuários para garantir que os dados informados atendam às regras de negócio e restrições do sistema.

**Síntese:** Para cada campo do cadastro, serão testadas as situações mais comuns de uso e erro. 
No nome completo, verifica-se se o sistema aceita letras com espaços e acentos, e se rejeita números, caracteres especiais, campo vazio, apenas espaços e textos muito longos. 
No e-mail, testa-se se o formato contém @ e domínio válido, rejeitando ausência de @, domínio incompleto, espaços e endereços duplicados. 
No telefone, valida-se se o DDD e a quantidade de dígitos estão corretos, bloqueando letras, números a mais ou a menos e DDDs inexistentes. 
Na data de nascimento, confirma-se se o sistema aceita datas reais no formato DD/MM/AAAA e rejeita dias e meses inválidos, datas futuras, a data de hoje e datas muito antigas. 
No endereço, verifica-se se o CEP aceita apenas números no formato correto e preenche os campos automaticamente, além de rejeitar CEP inválido, incompleto ou com letras, e se cidade e estado aceitam apenas valores válidos. 

---

## Campos Testados

- Nome completo
- E-mail
- Número de telefone
- Data de nascimento
- Endereço (Rua, Cidade, Estado, CEP)

---


### 1. Campo: Nome Completo

| ID | Cenário | Entrada | Resultado Esperado | Status |
|----|---------|---------|-------------------|--------|
| 01 | Nome válido com espaço | `Maria Eduarda de Quadros` | Campo aceito, dado salvo | Sistema deve aceitar a entrada |
| 02 | Apenas 1 caractere | `M` | Erro: mínimo de caracteres não atingido | Sistema deve exibir mensagem de erro |
| 03 | Campo vazio | ` ` | Erro: campo obrigatório | Sistema deve exibir mensagem de erro |
| 04 | Números no nome | `Maria1` | Erro: apenas letras são permitidas | Sistema deve exibir mensagem de erro |
| 05 | Caracteres especiais | `!@#$%` | Erro: caracteres inválidos | Sistema deve exibir mensagem de erro |
| 06 | Limite máximo (200+ chars) | `MMM...` (200x) | Erro: limite de caracteres excedido | Sistema deve exibir mensagem de erro |
| 07 | Nome com acentos | `María Eduarda de Quadros` | Campo aceito normalmente | Sistema deve aceitar a entrada |
| 08 | Apenas espaços | `   ` | Erro: campo não pode ser só espaços | Sistema deve exibir mensagem de erro |


---

### 2. Campo: E-mail

| ID | Cenário | Entrada | Resultado Esperado | Status |
|----|---------|---------|-------------------|--------|
| 09 | E-mail válido | `maria@magazord.br` | E-mail aceito | Sistema deve aceitar a entrada |
| 10 | Sem arroba (@) | `maria.br` | Erro: formato inválido | Sistema deve exibir mensagem de erro |
| 11 | Sem domínio após arroba (@) | `maria@` | Erro: formato inválido | Sistema deve exibir mensagem de erro |
| 12 | Campo vazio | ` ` | Erro: campo obrigatório | Sistema deve exibir mensagem de erro |
| 13 | E-mail duplicado | `maria@magazord.br` | Erro: e-mail já cadastrado | Sistema deve exibir mensagem de erro |
| 14 | Espaços no e-mail | `maria e@magazord.br` | Erro: formato inválido | Sistema deve exibir mensagem de erro |
| 15 | E-mail com subdomínio | `maria@magazord.ind.br` | Campo aceito | Sistema deve aceitar a entrada |


---

### 3. Campo: Número de Telefone

| ID | Cenário | Entrada | Resultado Esperado | Status |
|----|---------|---------|-------------------|--------|
| 16 | Celular com DDD formatado | `(47) 99999-9999` | Número aceito | Sistema deve aceitar a entrada|
| 17 | Fixo com DDD | `(47) 3333-3333` | Número aceito | Sistema deve aceitar a entrada |
| 18 | Mais dígitos que o permitido | `47999999999999` | Erro: número inválido | Sistema deve exibir mensagem de erro |
| 19 | Letras no campo | `maria-ed` | Erro: apenas números | Sistema deve exibir mensagem de erro |
| 20 | Campo vazio | ` ` | Erro: campo obrigatório | Sistema deve exibir mensagem de erro |
| 21 | Número incompleto | `47 9999` | Erro: número incompleto | Sistema deve exibir mensagem de erro |
| 22 | DDD inválido | `(99) 99999-9999` | Erro: DDD inválido | Sistema deve exibir mensagem de erro |

---

### 4. Campo: Data de Nascimento

| ID | Cenário | Entrada | Resultado Esperado | Status |
|----|---------|---------|-------------------|--------|
| 23 | Data válida | `25/11/2004` | Data aceita | Sistema deve aceitar a entrada |
| 24 | Dia inválido (35) | `35/01/2000` | Erro: data inválida | Sistema deve exibir mensagem de erro |
| 25 | Mês inválido (15) | `15/14/2000` | Erro: data inválida | Sistema deve exibir mensagem de erro |
| 26 | Data futura | `25/11/2099` | Erro: data não pode ser futura | Sistema deve exibir mensagem de erro |
| 27 | Campo vazio | ` ` | Erro: campo obrigatório | Sistema deve exibir mensagem de erro |
| 28 | Formato errado | `2025-11-25` | Erro: formato inválido (esperado DD/MM/AAAA) | Sistema deve exibir mensagem de erro |
| 29 | Data de hoje | Data atual | Erro: idade incompatível | Sistema deve exibir mensagem de erro |
| 30 | Data muito antiga | `01/01/1880` | Erro: data fora do intervalo permitido | Sistema deve exibir mensagem de erro |

---

### 5. Campo: Endereço (Rua, Cidade, Estado, CEP)

| ID | Campo | Cenário | Entrada | Resultado Esperado | Status |
|----|-------|---------|---------|-------------------|--------|
| 31 | CEP | CEP válido | `99460-000` | CEP aceito, campos preenchidos automaticamente | Sistema deve aceitar a entrada |
| 32 | CEP | CEP inválido | `00000-000` | Erro: CEP não encontrado | Sistema deve exibir mensagem de erro |
| 33 | CEP | CEP com letras | `9M06A-000` | Erro: formato inválido | Sistema deve exibir mensagem de erro |
| 34 | CEP | CEP com menos dígitos | `9946-00` | Erro: CEP incompleto | Sistema deve exibir mensagem de erro |
| 35 | CEP | Campo CEP vazio | ` ` | Erro: campo obrigatório | Sistema deve exibir mensagem de erro |
| 36 | Rua | Campo Rua vazio | ` ` | Erro: campo obrigatório | Sistema deve exibir mensagem de erro |
| 37 | Estado | UF inválida | `YY` | Erro: estado inválido | Sistema deve exibir mensagem de erro |
| 38 | Cidade | Cidade com números | `Ibirama123` | Erro: apenas letras permitidas | Sistema deve exibir mensagem de erro |
| 39 | Endereço | Todos os campos válidos | `Rua B, 200, Colorado, RS, 99460-000` | Endereço salvo com sucesso | Sistema deve aceitar a entrada |

---

### 6. Testes Complementares

| ID | Campo | Cenário | Entrada | Resultado Esperado | Status |
|----|-------|---------|---------|-------------------|--------|
| 40 | Todos | SQL Injection | `' OR 1=1 --` | Erro: entrada bloqueada pelo sistema | Sistema deve exibir mensagem de erro |
| 41 | Nome | XSS Script | `<script>alert('xss')</script>` | Erro: caracteres não permitidos | Sistema deve exibir mensagem de erro |
| 42 | Todos | Copiar e colar dado válido | Dado colado via Ctrl+V | Sistema aceita normalmente | Sistema deve aceitar a entrada |
| 43 | Todos | Salvar sem alterar nada | Dados iguais ao cadastro atual | Sistema salva sem erros | Sistema deve aceitar a entrada |
| 44 | Todos | Fechar sem salvar | Clicar em Fechar sem salvar | Sistema pergunta se deseja descartar alterações | Sistema deve aceitar a entrada |

---


## DESAFIO | Análise de Erro

### Causa do Erro

Há uma inconsistência entre a data de referência e a data de vencimento:

```xml
<!-- Referência: 05/2023 -->
<referencia>
    <mes>05</mes>
    <ano>2023</ano>
</referencia>

<!-- Vencimento: 01/2024 -->
<dataVencimento>2024-01-11</dataVencimento>
```

A referência e o vencimento devem ser compatíveis. 
Como os valores são de períodos diferentes, a guia foi rejeitada com erro 700.

---

## Solução

Corrigir o XML alinhando a referência ao mesmo período do vencimento:

```xml

<referencia>
    <mes>01</mes>
    <ano>2024</ano>
</referencia>

<dataVencimento>2024-01-11</dataVencimento>
```

---

*Versão: 1.0 — Teste para vaga de Estágio em Analista de Qualidade | Magazord*
