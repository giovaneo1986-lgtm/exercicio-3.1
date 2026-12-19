# Diagrama AS-IS: emissão de passaporte comum

Feito a partir de [C_blueprint_asis.md](C_blueprint_asis.md). Mostra o caminho normal e os desvios das três falhas críticas (rodada 8 da entrevista).

**Como ler:** seta cheia é o caminho normal. Seta tracejada é apoio ou informação. Seta grossa e caixa vermelha são desvios causados por falha crítica.

```mermaid
flowchart TB
    subgraph CIDADAO["Ações do Cidadão"]
        E1["1. Procura informação em casa"]
        E2["2. Preenche o formulário"]
        E3["3. Paga a taxa"]
        E4["4. Agenda"]
        E5["5. Vai ao posto"]
        E6["6. Aguarda"]
        E7["7. Retira o passaporte"]
    end

    subgraph FRONT["Frontstage: visível"]
        FORM["Conta Gov.br e formulário"]
        PAG["PagTesouro"]
        AGE["Agendamento pela internet"]
        ATE["Atendente do posto"]
        CON["Consulta de andamento e e-mail"]
    end

    subgraph BACK["Backstage: invisível"]
        SIN["SINPA"]
        AUT["Autoridade concedente"]
        CMB["Casa da Moeda"]
        TRA["Transportadoras"]
    end

    subgraph SUP["Processos de Suporte"]
        DPAS["DPAS"]
        ARR["Sistema de Arrecadação da PF"]
        DLOG["Contrato da DLOG/CGAD"]
        ORC["Orçamento"]
    end

    E1 -->|"entra no site oficial"| E2
    E2 -->|"informa os dados"| FORM
    FORM -->|"gera o protocolo e a taxa"| E3
    E3 -->|"paga por PIX, cartão ou boleto"| PAG
    PAG -->|"envia a confirmação"| ARR
    ARR -->|"libera o agendamento"| AGE
    AGE -->|"mostra as vagas"| E4
    E4 -->|"comparece no dia marcado"| E5
    E5 -->|"entrega documentos e biometria"| ATE
    ATE -->|"encaminha o pedido"| AUT
    ATE -->|"informa o prazo"| E6
    AUT -->|"concede e autoriza a produção"| CMB
    CMB -->|"entrega a caderneta personalizada"| TRA
    TRA -->|"leva ao posto"| ATE
    E6 -->|"consulta"| CON
    CON -->|"avisa que está disponível"| E7
    ATE -->|"confere a biometria e entrega"| E7

    SIN -.->|"envia avisos"| CON
    FORM -.->|"aviso de protocolo, integração não documentada"| SIN
    DPAS -.->|"participa da revisão das páginas"| E1
    DLOG -.->|"contrata"| CMB
    ORC -.->|"autoriza o gasto"| DLOG

    F2["⚠ F2: formulário trava ou sistema cai"]
    F5["⚠ F5: pagou e não consegue agendar"]
    F8["⚠ F8: produção para por falta de orçamento"]

    FORM ==>|"sistema fora do ar"| F2
    F2 ==>|"tenta de novo após 24 horas"| E2
    ARR ==>|"pagamento não reconhecido"| F5
    F5 ==>|"consulta os protocolos e tenta de novo"| E4
    ORC ==>|"limite de gasto esgotado"| F8
    F8 ==>|"interrompe a fabricação"| CMB
    F8 ==>|"espera sem previsão"| E6

    classDef falha fill:#fde2e2,stroke:#b42318,color:#1f1f1f
    class F2,F5,F8 falha
```

## Passagens entre os atores

| De | Para | O que passa | Cruza a Linha de Visibilidade? |
|---|---|---|---|
| Cidadão | Formulário | Dados pessoais, com a conta Gov.br | Não |
| PagTesouro | Sistema de Arrecadação da PF | Confirmação do pagamento | Sim, some da vista do cidadão |
| Sistema de Arrecadação da PF | Agendamento | Liberação para marcar horário | Sim, volta a aparecer |
| Atendente | Autoridade concedente | Pedido conferido | Sim, some da vista do cidadão |
| Autoridade concedente | Casa da Moeda | Autorização para produzir | Não, tudo escondido |
| Casa da Moeda | Transportadoras | Caderneta personalizada | Não, tudo escondido |
| Transportadoras | Atendente | Caderneta para entrega | Sim, volta a aparecer |
| SINPA | Cidadão | E-mail de passaporte disponível | Sim, volta a aparecer |

## O que o diagrama mostra

- **F2** devolve o cidadão à etapa 2. Não há caminho em papel.
- **F5** prende o cidadão entre a etapa 3 e a 4, depois de já ter pago.
- **F8** nasce no suporte e chega ao cidadão na etapa 6, sem que ele tenha o que fazer.

A passagem da autoridade concedente para a Casa da Moeda resume a sequência do serviço. O modo como a ordem de produção é enviada não está documentado publicamente.
