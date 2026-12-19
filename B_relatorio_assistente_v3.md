# Relatório v3 (final): como opera hoje a emissão de passaporte comum

**Assistente 1:** Claude (Anthropic)
**Data:** 18/12/2026
**Escopo:** passaporte comum, no Brasil, pela Polícia Federal (PF)
**Gatilho da revisão:** auditoria 2, feita pelo ChatGPT (`B_relatorio_auditoria_v2.md`)

## 1. O que mudou da v2 para a v3 e por quê

| Ponto da auditoria 2 | O que foi apontado | Tratamento | Mudança na v3 |
|---|---|---|---|
| 1, 9, 11, 12, 17, 18 | Itens considerados resolvidos, em todo ou em boa parte | **Mantidos** | Sem mudança de conteúdo. |
| 2 | A nota de 96% não pode ser conferida depois | **Corrigido** | Retirei o número. Ele não sustentava nenhuma conclusão. |
| 3 | DPAS "responde pelo conteúdo" vai além da fonte | **Corrigido** | O texto diz que a DPAS participa da revisão das páginas do serviço [2]. |
| 4 | Papel do SINPA no formulário novo | **Pendente** | O SINPA aparece só onde há fonte: avisos de protocolo, de passaporte disponível e de avaliação [2]. |
| 5 | Sistema de Arrecadação da PF | **Resolvido na v2** | Sem mudança. |
| 6 | Prazos de pagamento imprecisos | **Corrigido** | Entraram os prazos por meio de pagamento [7]. A conferência revelou um problema novo: as páginas da PF trazem prazos diferentes para o mesmo meio. Virou fail point. |
| 7 | Idades tratadas como regra sem exceção | **Corrigido** | Incluí a ressalva de que há situações excepcionais e de que a lista individual da PF prevalece. |
| 8 | Contagem de três sites patrocinados | **Defendido** | A contagem é da matéria, não minha. O texto diz que os sites oficiais "aparecem abaixo de três sites patrocinados" e informa que a pesquisa foi feita em 22/09/2024 [8]. Continua sendo um teste único. |
| 10 | Duração da interrupção de 2024 | **Corrigido** | Retirei a duração. Ficaram os fatos da nota da PF [11]. |
| 13 | Quem decide a concessão | **Corrigido em parte, com pendência** | O decreto atribui a decisão à "autoridade concedente" [6]. A v3 separa essa decisão do trabalho do atendente. O que é automático segue **pendente**. |
| 14 | Processo da CGU é de 2016 | **Corrigido** | O trecho está rotulado como retrato de 2016, sem afirmar que a rotina atual é igual. |
| 15 | Guarda no posto e recibo | **Corrigido em parte, com pendência** | O recibo foi ligado ao art. 21 do decreto [6]. A guarda está limitada ao que se sabe: prazo de 90 dias. Responsável e controles seguem **pendentes**. |
| 16 | LGPD: posição da PF tratada como resolvida | **Corrigido** | A seção 6 separa o que a PF declara da dúvida jurídica e cita a exigência legal de fins exclusivos [14]. |
| 19 | Quantidade sem total anual | **Corrigido** | Separei a estimativa de demanda, de 2016, do limite do contrato: até 2.515.000 unidades no 4º aditivo [15]. |
| 20 | Erro na caderneta simplificado demais | **Corrigido** | A v3 distingue erro de impressão, informação errada do titular e erro que já estava no documento [10]. |
| 21 | Falta de contrato para envio ao celular sem prova | **Defendido, com ressalva de data** | Quem afirma é a própria DPAS: a PF "não possui contrato de serviço dessa natureza", em relação ao envio ao celular [2]. O relatório cobre 2021 a 2023, e a situação atual não foi confirmada. |
| 22 | Contornos misturam observação e orientação | **Corrigido** | A seção 7 indica a origem de cada conduta e explicita o custo de voltar ao posto distante. |

## 2. Resumo

O cidadão faz o pedido pela internet, mas precisa ir ao posto para o atendimento e para a retirada. O percurso esperado tem duas idas, e uma pendência pode exigir outra.

Entre as visitas, o pedido depende de atores que ele não vê: a autoridade que concede, a Casa da Moeda que fabrica, as transportadoras e a área que cuida do contrato e do orçamento. Boa parte das falhas aparece na linha de frente, mas nasce nos bastidores.

## 3. Jornada por etapa

| Etapa | Ação do cidadão | Evidências | Linha de frente | Bastidores | Suporte |
|---|---|---|---|---|---|
| 1. Procura informação | Pesquisa e separa documentos | Página do serviço, lista de documentos, anúncios | Portal Gov.br e site da PF | DPAS participa da revisão das páginas | Portal Gov.br |
| 2. Preenche o formulário | Entra com a conta Gov.br e completa os dados | Formulário, protocolo, e-mail | Formulário eletrônico | SINPA envia o aviso de protocolo | Dados da conta Gov.br |
| 3. Paga a taxa | Paga R$ 257,25 | QR Code, boleto, comprovante | PagTesouro e bancos | Compensação e identificação do pagamento | Sistema de Arrecadação da PF |
| 4. Agenda | Escolhe posto, dia e hora | Vagas e confirmação | Agendamento eletrônico | Oferta de vagas por unidade | Rede de postos |
| 5. Vai ao posto | Apresenta originais, tira foto e colhe digitais | Documentos, câmera, leitor de digitais, prazo informado | Atendente | Autoridade concedente decide | Equipamentos e espaço |
| 6. Aguarda | Consulta o andamento | Tela de consulta, e-mail | Consulta de andamento | Casa da Moeda fabrica e personaliza; transportadora leva ao posto | Contrato, orçamento, logística |
| 7. Retira | Volta ao posto e confere os dados | Caderneta e documento de identidade | Atendente | Conferência biométrica | Guarda por até 90 dias |

## 4. Bastidores em detalhe

**Atendimento e decisão.** O atendente confere documentos e formulário, corrige dados e coleta digitais e foto [1][4]. A decisão é da autoridade concedente, que pode pedir outros documentos se houver fundadas razões [6]. As condições incluem:

- alistamento eleitoral para maiores de 18 anos e situação do voto entre 18 e 70 anos;
- serviço militar para homens de 19 a 45 anos;
- não ser procurado pela Justiça nem estar impedido de obter passaporte.

Há situações excepcionais, e vale a lista individual de documentos da PF. Não há descrição pública de quais verificações são automáticas.

**Fabricação.** Em 2016, a CGU descreveu impressão, duas críticas de qualidade, personalização, verificação, expedição e guarda [9]. Não encontrei descrição equivalente mais recente.

**Contrato e quantidade.** A distribuição e a entrega integram o contrato com a Casa da Moeda [13]. O 4º aditivo, de 2025, fixou até 2.515.000 unidades [15].

**Orçamento.** A produção depende de dotação autorizada. Em 2025, o serviço arrecadou R$ 720,4 milhões e teve custo apropriado de R$ 938,0 milhões [16].

**Correção de erro [10].**

- Erro de impressão ou digitação: nova caderneta sem custo.
- Informação errada que o titular deixou de corrigir no atendimento: cancelamento e nova taxa.
- Erro que já estava no documento apresentado: é preciso corrigir o documento e pagar nova taxa.
- Falta de acento ou abreviação: em geral, não impede o uso.

## 5. Fail points

| # | Etapa | Falha | Evidência | Consequência | Força da evidência |
|---|---|---|---|---|---|
| 1 | 1 | Site intermediário parece oficial | Matéria de 2024 relata três patrocinados acima do oficial e cobrança de R$ 149 [8] | Paga duas vezes e entrega dados a terceiros | Média: um teste e queixas |
| 2 | 2 | Formulário trava | 36% de 53 conselheiros relataram falha; 32%, dificuldade no formulário [2] | Recomeça ou desiste | Média: amostra pequena, antes do novo formulário |
| 3 | 2 | Conta Gov.br obrigatória | Exigência desde 14/12/2026, inclusive para menores [3] | Pode barrar quem tem dificuldade digital | Baixa: inferência |
| 4 | 3 | Prazo de pagamento confuso | PIX consta como imediato em uma página [1] e como cerca de 10 minutos, até 24 horas úteis ou até 72 horas, em outra [7]. Boleto leva até 72 horas úteis [7] | Não sabe quando poderá agendar | Alta: textos da própria PF |
| 5 | 3 e 4 | Pagamento não localizado | PF mantém página para o problema e cita protocolos duplicados [12] | Pagou e não consegue agendar | Alta quanto à existência, sem frequência |
| 6 | 4 | Unidade sem vagas | PF orienta procurar outra unidade [5] | Desloca-se duas vezes ou espera | Alta quanto à existência, sem dado por posto |
| 7 | 5 | Pendência de documento | Exigência de originais [1] | Nova ida ao posto | Baixa: sem dado público |
| 8 | 2 a 5 | Sistema indisponível | Orientação é tentar após 24 horas [17]; em 2024, o agendamento foi interrompido após tentativa de invasão [11] | Pedido parado, pois não há via em papel | Alta |
| 9 | 6 | Produção parada por orçamento | 175 mil pedidos represados em 2017 [18]; retomada em 24/12/2022 [4] | Espera sem previsão | Alta |
| 10 | 6 | E-mail não chega ou não é lido | Reconhecido pela DPAS [2] | Não sabe que o passaporte chegou | Alta |
| 11 | 7 | Prazo de 90 dias vence | Regra oficial [1] | Perde o passaporte e a taxa | Alta quanto à regra, sem frequência |

## 6. Dados pessoais

**O que a PF declara.** O extrato do relatório de impacto indica a PF como controladora e operadora e fundamenta o tratamento no art. 4º, inciso III, alíneas "a" e "d", da LGPD [19].

**A dúvida.** Esse inciso vale para tratamento com fins exclusivos de segurança pública, defesa, segurança do Estado ou investigação penal [14]. Emitir passaporte também é um serviço administrativo prestado ao cidadão. Este relatório não conclui se a exceção cobre todo o processo.

**O que falta.** O extrato não informa prazo de retenção nem compartilhamento com a Casa da Moeda e o Gov.br.

## 7. O que o cidadão faz para contornar

| Conduta | Origem da informação | Custo |
|---|---|---|
| Busca vaga em outra cidade | Orientação da PF [5] | Volta ao mesmo posto distante para retirar |
| Recupera o protocolo | Orientação da PF [20] | Baixo |
| Cria novo protocolo | Orientação da PF só para erro específico [4] | Pode gerar duplicidade |
| Paga intermediário | Queixas relatadas na imprensa [8], sem frequência | Taxa extra, sem substituir a oficial |
| Consulta o andamento | Página oficial [1] | Depende de lembrar |

## 8. Normativos

Decreto nº 5.978/2006 (arts. 20, 21 e 27); Lei nº 13.460/2017; Lei nº 10.048/2000; Lei nº 5.895/1973; Lei nº 13.709/2018; Instrução Normativa nº 173/2020, citada na página do serviço.

## 9. Pendências

- Texto da IN 270/2023 e integração entre Gov.br, formulário e SINPA.
- Verificações automáticas e bases consultadas.
- Espera por vaga, faltas e pendências por posto.
- Responsável e controles da guarda no posto e no transporte.
- Situação atual do envio de mensagens ao celular.
- Alcance da exceção da LGPD.

## 10. Fontes

1. Gov.br, "Obter passaporte", 14/12/2026: https://www.gov.br/pt-br/servicos/obter-passaporte-comum-para-brasileiro
2. Ouvidoria da PF, Anexo VI, 2021/2023: https://www.gov.br/pf/pt-br/canais_atendimento/ouvidoria/relatorios-do-conselho-de-usuarios/anexo-vi-dpas.pdf
3. PF, novo formulário, 14/12/2026: https://www.gov.br/pf/pt-br/assuntos/noticias/2026/12/pf-lanca-novo-formulario-de-solicitacao-de-passaporte-integrado-ao-gov.br
4. PF, dúvidas frequentes: https://www.gov.br/pf/pt-br/assuntos/passaporte/ajuda/duvidas_
5. PF, instruções de agendamento: https://www.gov.br/pf/pt-br/assuntos/passaporte/ajuda/duvidas_/agendamento/agendamento-opcoes
6. Decreto nº 5.978/2006: https://www2.camara.leg.br/legin/fed/decret/2006/decreto-5978-4-dezembro-2006-547404-normaatualizada-pe.html
7. PF, pagamento da taxa: https://www.gov.br/pf/pt-br/assuntos/passaporte/documentacao/formulario/pagar-taxa/pagamento-da-taxa
8. O Povo, 22/09/2024: https://www.opovo.com.br/noticias/brasil/2024/09/22/pf-monitora-sites-que-cobram-taxa-para-intermediar-obtencao-de-passaporte.html
9. CGU, Relatórios nº 201701440 e nº 201603183, exercício de 2016 (cópia em veículo de imprensa): https://jornalggn.com.br/wp-content/uploads/2022/08/Auditoria-CMB.pdf
10. PF, erro no passaporte: https://www.gov.br/pf/pt-br/assuntos/passaporte/ajuda/duvidas_/caderneta/caderneta-dado-errado-o-que
11. PF, nota de abril de 2024: https://www.gov.br/pf/pt-br/assuntos/noticias/2024/04/pf-investiga-tentativa-de-invasao-ao-sistema-da-instituicao
12. PF, pagamento não identificado, 25/09/2023: https://www.gov.br/pf/pt-br/assuntos/passaporte/documentacao/formulario/pagar-taxa/agendamento/pagamento-nao-identificado
13. PF, 2º aditivo ao Contrato nº 40/2022: https://www.gov.br/pf/pt-br/assuntos/licitacoes/2022/diretoria-de-administracao-e-logistica-policial-dlog/contratos/t2-ao-contrato-40-2022-cgad-e-casa-da-moeda-do-brasil/t2-c-40-2022-cgad-e-cmb-prorrogacao-2023-2024-com-publicacao-do-extrato-no-dou.pdf
14. Lei nº 13.709/2018, art. 4º: https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm
15. PF, 4º aditivo ao Contrato nº 40/2022, 2025: https://www.gov.br/pf/pt-br/assuntos/licitacoes/2022/diretoria-de-administracao-e-logistica-policial-dlog/contratos/t4-ao-contrato-40-2022-cgad-e-casa-da-moeda-do-brasil
16. PF, demonstrativo de receitas e despesas: https://www.gov.br/pf/pt-br/acesso-a-informacao/receitas-e-despesas/demonstrativo-emissao-de-passaportes
17. PF, sistema indisponível: https://www.gov.br/pf/pt-br/assuntos/passaporte/duvidas?sistema-indisponivel
18. Folha Vitória, julho de 2017: https://www.folhavitoria.com.br/geral/pf-diz-que-175-mil-pedidos-de-passaporte-ficaram-represados/
19. PF, extrato do relatório de impacto: https://www.gov.br/pf/pt-br/acesso-a-informacao/tratamento-de-dados-pessoais/ObterPassaporteextrato.pdf
20. PF, recuperar número do protocolo: https://www.gov.br/pf/pt-br/assuntos/passaporte/ajuda/duvidas_/protocolo/protocolo-recuperar-numero-de-protocolo
