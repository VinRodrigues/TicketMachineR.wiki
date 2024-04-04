# ATIVIDADE 6 - TICKET MACHINE CORRIGIDO
PROFESSOR: CALEBE DE PAULA

MEMBROS: IAN ROCHA 22.119.051-5 | VINÍCIUS RODRIGUES 22.120.057-9
 

***


# **Ticket Machine** 

## 1. Engenharia de Requisitos
As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem
um bilhete quando um cliente insere a quantia correta para pagar a passagem. As
máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda
sua operação.
### 1.1 _**Catálogo dos Atores**_
 |**Ator** | **Descrição** |
| --- | --- |
| Cliente | Usuário da máquina de vender bilhetes.|
### 1.2 _**Diagrama de caso de uso**_
![image](https://github.com/VinRodrigues/TicketMachineR/assets/99925877/fc4c826c-8f8d-4990-b639-011fc0cd9c9f)
### 1.3 _**Especificação de Caso de Uso**_
#### 1.3.1 _**CSU01 – Inserir dinheiro**_

| Identificador|CSU01 |
| --- | --- |
| **Nome**|Inserir dinheiro |
| **Atores**|Cliente |
| **Sumario**| Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda.|
| **Complexidade**|Médio |
| **Regras Negocio**|N/D |
| **Pré-Condições**|N/D |
| **Pós-Condição**|O valor inserido é adicionado ao saldo total disponível. |
| **Pontos de Inclusão**|N/D|
| **Pontos de Extensão**|N/D |


| Fluxo Principal |
| --- |

|**Ações do Ator**|**Ações do Sistema**|
| --- | --- |
| 1. O Cliente insere uma nota de papelmoeda.| |
| |2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes. |
| |3. O Sistema valida a nota de papel-moedainserida. |
| |4. O Sistema adiciona o valor ao saldo disponível. |
| |5. O Sistema informa que a nota de papelmoeda foi aceita. |
| |6. O sistema informa o saldo atual. Caso de Uso é encerrado.|

| Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda. |
| --- |

|**Ações do Ator**|**Ações do Sistema**|
| --- | --- |
| | 1. O Sistema devolve a nota de papelmoeda|
| |2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda é inválida. |
|3. O Cliente retira a nota de papel-moeda. | |
| |4. Volta ao passo 6 do Fluxo Principal. |

***

#### 1.3.2 _**CSU02 – Solicitar bilhete**_

| Identificador|CSU02 |
| --- | --- |
| **Nome**|Solicitar bilhete |
| **Atores**|Cliente |
| **Sumario**| Um único bilhete de transporte é impresso.|
| **Complexidade**|Fácil |
| **Regras Negocio**|N/D |
| **Pré-Condições**|N/D |
| **Pós-Condição**|Um bilhete é impresso e seu valor é debitado do saldo |
| **Pontos de Inclusão**|N/D|
| **Pontos de Extensão**|N/D |


| Fluxo Principal |
| --- |

|**Ações do Ator**|**Ações do Sistema**|
| --- | --- |
| 1. O Cliente solicita impressão do bilhete de transporte.| |
| |2. O Sistema verifica o saldo e emite o bilhete. |
| |3. O sistema informa o saldo atual. Caso de Uso é encerrado. |

| Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete. |
| --- |

|**Ações do Ator**|**Ações do Sistema**|
| --- | --- |
| | 1. O Sistema informa que o saldo é insuficiente.|
| |2. Volta ao passo 3 do Fluxo Principal.|

***

#### 1.3.2 _**CSU03 – Solicitar troco**_

| Identificador|CSU03 |
| --- | --- |
| **Nome**|Solicitar troco |
| **Atores**|Cliente |
| **Sumario**| O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda.|
| **Complexidade**|Fácil |
| **Regras Negocio**|N/D |
| **Pré-Condições**|N/D |
| **Pós-Condição**|O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado. |
| **Pontos de Inclusão**|N/D|
| **Pontos de Extensão**|N/D |


| Fluxo Principal |
| --- |

|**Ações do Ator**|**Ações do Sistema**|
| --- | --- |
| 1. O Cliente solicita devolução do saldo restante como troco.| |
| |2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papelmoeda. |
| |3. O Sistema zera o valor do saldo. |
| |3. O sistema informa o saldo atual. Caso de Uso é encerrado. |

### 1.4 _**Protótipos**_
#### 1.4.1 _**Tela principal**_

![image](https://github.com/VinRodrigues/TicketMachineR/assets/99925877/a9506270-8878-45fd-88b5-b4f5683e91f8)
