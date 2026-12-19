# Service Blueprint AS-IS: emissão de passaporte comum

**Aluno:** Giovane de Almeida Oliveira
**Serviço:** emissão de passaporte comum pela Polícia Federal (PF), no Brasil
**Data do retrato:** 18/12/2026
**Bases:** fatos de [B_relatorio_assistente_v3.md](B_relatorio_assistente_v3.md) e decisões de [C_grill_transcript.md](C_grill_transcript.md)

Este é o serviço como funciona hoje, sem propostas de melhoria. A jornada segue a ótica do cidadão e começa em casa, antes do formulário.

## 1. Blueprint

| Camada \ Etapa | 1. Procura informação | 2. Preenche o formulário | 3. Paga a taxa | 4. Agenda | 5. Vai ao posto | 6. Aguarda | 7. Retira o passaporte |
|---|---|---|---|---|---|---|---|
| **Evidências Físicas** | Página do serviço, lista de documentos, anúncios em buscador | Tela do formulário, número de protocolo, e-mail de protocolo | QR Code do PIX, boleto, comprovante | Tela de vagas, confirmação do horário | Documentos originais, câmera, leitor de digitais | Tela de consulta, e-mail de passaporte disponível | Caderneta pronta, documento de identidade |
| **Ações do Cidadão** | Pesquisa em casa e separa documentos | Entra com a conta Gov.br e completa os dados | Paga R$ 257,25 | Escolhe posto, dia e hora | Apresenta documentos, tira foto e colhe digitais | Espera e consulta o andamento | Volta ao mesmo posto e confere os dados |
| — ***Linha de Interação*** — | — | — | — | — | — | — | — |
| **Frontstage** (visível) | Site oficial | Conta Gov.br e formulário | PagTesouro | Agendamento pela internet | Atendente confere documentos e coleta biometria | Consulta de andamento e e-mail, que informam pouco | Atendente faz a conferência biométrica e entrega |
| — ***Linha de Visibilidade*** — | — | — | — | — | — | — | — |
| **Backstage** (invisível) | Nenhuma ação por pedido | SINPA envia o aviso de protocolo | Identificação do pagamento | Unidade da PF oferta as vagas | Autoridade concedente decide o pedido | Casa da Moeda fabrica e personaliza; transportadoras levam ao posto; SINPA avisa a chegada | Posto guarda a caderneta por até 90 dias |
| — ***Linha de Interação Interna*** — | — | — | — | — | — | — | — |
| **Processos de Suporte** | DPAS participa da revisão das páginas | Dados da conta Gov.br | Sistema de Arrecadação da PF | Sistema de Arrecadação da PF libera o agendamento | Equipamentos e espaço do posto | Orçamento; contrato da DLOG/CGAD com a Casa da Moeda | DPAS avalia propostas de melhoria dos usuários |
| **⚠ Fail points** | F1. Site que parece oficial | **F2. CRÍTICO: formulário trava ou sistema cai**; F3. Conta Gov.br obrigatória (*hipótese*) | F4. Prazo de pagamento confuso; **F5. CRÍTICO: pagou e não consegue agendar** | **F5** continua aqui; F6. Unidade sem vagas | F7. Pendência de documento; **F2** também atinge o posto | **F8. CRÍTICO: produção para por falta de orçamento**; F9. E-mail não chega ou não é lido | F10. Prazo de 90 dias vence |

## 2. O que cada linha separa

- **Linha de Interação:** separa o que o cidadão faz do que o serviço faz diante dele.
- **Linha de Visibilidade:** separa o que ele vê do que fica escondido. Na etapa 6, a consulta e o e-mail ficam acima da linha porque existem, mas informam pouco. Não foi encontrado aviso ao cidadão quando a produção atrasa ou para (rodada 3).
- **Linha de Interação Interna:** separa quem atua em cada pedido de quem sustenta o serviço inteiro.

**Regra usada abaixo da Linha de Visibilidade:** quem faz parte do caminho de cada pedido fica no backstage. Os demais ficam no suporte (rodadas 4 e 6).

| Ator | Camada | Por quê |
|---|---|---|
| Autoridade concedente | Backstage | Decide cada pedido |
| SINPA | Backstage | Envia avisos sobre cada pedido |
| Casa da Moeda | Backstage | Fabrica e personaliza a caderneta de cada pessoa |
| Transportadoras | Backstage | Levam cada caderneta ao posto |
| DPAS | Suporte | Cuida do serviço, não de um pedido específico |
| DLOG/CGAD | Suporte | Mantém o contrato com a Casa da Moeda |
| Sistema de Arrecadação da PF | Suporte | Sustenta a confirmação dos pagamentos |

## 3. Fail points críticos

Critério: o cidadão não consegue resolver sozinho, e a falha está bem documentada (rodada 5).

| Falha | O que o cidadão vive | Onde nasce | O que ele consegue fazer |
|---|---|---|---|
| **F2. Formulário trava ou sistema cai** | Não consegue pedir, pagar ou agendar | Sistemas da PF. Em 2024, o agendamento foi interrompido por precaução, após tentativa de invasão | Sem urgência, tentar de novo após 24 horas. Não há pedido em papel |
| **F5. Pagou e não consegue agendar** | O dinheiro saiu, mas o pedido não anda | Identificação do pagamento. Uma causa é haver mais de um protocolo no mesmo CPF | Consultar os protocolos e usar o que tem a taxa paga |
| **F8. Produção para por falta de orçamento** | Espera sem previsão | Orçamento, abaixo da Linha de Interação Interna. Em 2017, cerca de 175 mil pedidos ficaram parados; em 2022, a produção também parou | Esperar |

A F8 mostra a distância entre onde a falha nasce e onde ela aparece: começa na camada mais escondida e atinge o cidadão quando ele já pagou e já foi ao posto.

## 4. Demais fail points

O relatório v3 lista 11 falhas. Aqui são 10, porque "formulário trava" e "sistema indisponível" foram reunidas na F2, como na rodada 5.

| Falha | Etapa | Consequência | Evidência |
|---|---|---|---|
| F1. Site que parece oficial | 1 | Paga duas vezes e entrega dados a terceiros | Matéria de 2024 e queixas |
| F3. Conta Gov.br obrigatória | 2 | Pode barrar quem tem dificuldade digital | **Hipótese.** Regra de 14/12/2026, que atinge todos os solicitantes; ainda sem dados |
| F4. Prazo de pagamento confuso | 3 | Não sabe quando poderá agendar | Páginas da PF com prazos diferentes para o PIX |
| F6. Unidade sem vagas | 4 | Espera, ou vai a outra cidade no atendimento e na retirada | Orientação da PF; sem dado por posto |
| F7. Pendência de documento | 5 | Precisa voltar | Exigência de originais; sem dado público |
| F9. E-mail não chega ou não é lido | 6 | Não sabe que o passaporte chegou | Reconhecido pela DPAS |
| F10. Prazo de 90 dias vence | 7 | Perde o passaporte e a taxa | Regra oficial |

## 5. Decisões da entrevista refletidas aqui

| Rodada | Decisão | Onde aparece |
|---|---|---|
| 1 | A jornada começa em casa, pesquisando | Etapa 1 e F1 |
| 2 | Manter sete etapas, para cada falha aparecer no lugar certo | Colunas do blueprint |
| 3 | Consulta e e-mail visíveis, porque existem, mas informam pouco | Frontstage da etapa 6 |
| 4 | Casa da Moeda e transportadoras no backstage | Etapa 6 e seção 2 |
| 5 | Três falhas críticas, recomendadas pelo Claude a pedido do aluno | F2, F5 e F8 |
| 6 | SINPA no backstage e DPAS no suporte | Etapas 1, 2, 6 e 7 |
| 7 | Conta Gov.br entra como hipótese, porque atinge todo mundo | F3 |
| 8 | Diagrama com o caminho normal e os desvios das três falhas críticas | [D_diagrama_asis.md](D_diagrama_asis.md) |

## 6. Limites deste retrato

- Foi feito com fontes públicas, sem entrevista com servidores nem observação em posto.
- Não se sabe quais verificações são automáticas, quanto se espera por vaga em cada unidade, quem contrata as transportadoras nem como a caderneta é controlada no posto.
- Alguns itens de apoio, como equipamentos do posto e oferta de vagas, vêm do relatório v3 e não foram discutidos na entrevista.
