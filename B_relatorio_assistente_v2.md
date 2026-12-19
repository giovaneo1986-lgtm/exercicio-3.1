# Relatório v2: como opera hoje a emissão de passaporte comum

**Assistente 1:** Claude (Anthropic)
**Data:** 18/12/2026
**Escopo:** passaporte comum, no Brasil, pela Polícia Federal (PF)
**Gatilho da revisão:** auditoria 1, feita pelo ChatGPT (`B_relatorio_auditoria_v1.md`)

## 1. Como cada falha da auditoria 1 foi tratada

| Falha | O que foi apontado | Tratamento | O que mudou |
|---|---|---|---|
| 1 | Duas idas ao posto não são garantia | **Corrigida** | O resumo diz que duas idas são o percurso esperado e que pendências podem exigir outra. |
| 2 | Avaliação de 96% sem data | **Corrigida** | Incluí a data da consulta e a ressalva de que a nota não mede cada posto ou etapa. |
| 3 | DPAS como mantenedora das páginas | **Corrigida em parte** | Retirei a atribuição formal. Mantive o que a Ouvidoria mostra: a DPAS responde pelo conteúdo das páginas e informou que as estava reformulando [2]. |
| 4 | SINPA registra o pedido e gera a taxa | **Corrigida em parte, com pendência** | Mantive o vínculo do SINPA com o protocolo, porque a DPAS informa que ele envia o aviso de protocolo gerado [2]. Retirei a geração da taxa. A integração com o Gov.br está **pendente**. |
| 5 | Nome do Sistema de Arrecadação sem fonte | **Defendida** | A expressão é da própria PF. A mensagem de erro do agendamento diz que não foi possível confirmar o pagamento "no Sistema de Arrecadação da PF" [4]. A arquitetura do sistema não é pública, e o texto não a descreve. |
| 6 | Compensação e reconhecimento são coisas diferentes | **Corrigida** | Viraram dois fail points: demora na compensação e pagamento não localizado. |
| 7 | Quitação militar e eleitoral ampla demais | **Corrigida** | O texto informa a quem cada exigência se aplica, conforme o decreto [6] e a lista da PF [4]. |
| 8 | Três sites patrocinados sem apoio na fonte | **Defendida em parte** | A matéria relata o teste feito em 22/09/2024 e afirma que os sites oficiais apareciam abaixo de três patrocinados [8]. Aceito que é um teste único e que não mede quantas pessoas se confundiram. A ressalva entrou no texto. |
| 9 | "Totalmente digitalizado" não vale para o serviço inteiro | **Corrigida** | A frase agora se limita ao pedido. Atendimento e retirada são presenciais. |
| 10 | Ataque de 2024: tentativa, não invasão | **Corrigida** | A fonte principal passou a ser a nota da PF, que fala em tentativa e interrupção por precaução [11]. A duração de cerca de uma semana segue com fonte secundária [12]. |
| 11 | "O único aviso depende do e-mail" | **Corrigida** | O e-mail é o único aviso enviado ao cidadão de que localizei registro. A consulta de andamento também informa, mas depende da iniciativa dele. |
| 12 | Ordem de chegada ou agendamento na retirada | **Sem correção, com pendência** | A própria auditoria confirma a afirmação. A distribuição por posto ficou **pendente**. |
| 13 | Etapa 5 comprimida | **Corrigida** | Foi dividida em verificações distintas, separando o que ocorre no posto do que não está documentado. |
| 14 | Bastidores ausentes | **Corrigida em parte, com pendência** | Entrou uma seção com fabricação, controle de qualidade, contrato, orçamento, erro e cancelamento. Estoque, guarda no posto e conciliação diária estão **pendentes**. |
| 15 | Evidências físicas incompletas | **Corrigida em parte, com pendência** | Incluí protocolo, comprovante, recibo e caderneta como documento de segurança. O controle no transporte está **pendente**. |
| 16 | LGPD apenas listada | **Corrigida** | Entrou a seção 6, com base no extrato do relatório de impacto da PF [13]. |
| 17 | Criar novo protocolo é arriscado | **Defendida em parte e corrigida** | A PF manda criar novo protocolo em um erro específico, quando o anterior foi afetado por falha do sistema [4]. Fora desse caso, o caminho é recuperar o protocolo existente [10]. O texto distingue as duas situações. |
| 18 | Pagar intermediário não é contorno necessário | **Corrigida** | Este relatório descreve o que as pessoas fazem, sem recomendar. A seção 7 diz que é opcional e não substitui a taxa. |

## 2. Resumo

O pedido é digital, mas o serviço não é: o percurso esperado inclui duas idas ao posto, uma para o atendimento e outra para a retirada. Pendência de documento pode exigir mais uma. Entre as duas visitas, o pedido passa por decisão, fabricação e transporte, fora da vista do cidadão.

Em 18/12/2026, a página oficial mostrava avaliação de 96%, com 79.138 avaliações [1]. O número é um indicador geral de satisfação e não prova que cada posto ou etapa funcione bem.

## 3. Jornada por etapa

| Etapa | Ação do cidadão | Evidências | Linha de frente | Bastidores | Suporte |
|---|---|---|---|---|---|
| 1. Procura informação | Pesquisa e separa documentos | Página do serviço, lista de documentos, anúncios | Portal Gov.br e site da PF | DPAS responde pelo conteúdo | Portal Gov.br |
| 2. Preenche o formulário | Entra com a conta Gov.br e completa os dados | Formulário, número de protocolo, e-mail | Formulário eletrônico | SINPA avisa a geração do protocolo | Dados da conta Gov.br |
| 3. Paga a taxa | Paga R$ 257,25 | QR Code, boleto, comprovante | PagTesouro e bancos | Compensação e reconhecimento do pagamento | Sistema de Arrecadação da PF |
| 4. Agenda | Escolhe posto, dia e hora | Vagas e confirmação | Agendamento eletrônico | Oferta de vagas por unidade | Rede de postos |
| 5. Vai ao posto | Apresenta originais e coleta biometria | Documentos, câmera, leitor de digitais, prazo informado | Atendente | Conferência e condições legais | Equipamentos e espaço |
| 6. Aguarda | Consulta o andamento | Tela de consulta, e-mail | Consulta de andamento | Decisão, fabricação, personalização e transporte | Contrato, orçamento, logística |
| 7. Retira | Volta ao mesmo posto e confere os dados | Caderneta, documento de identidade, recibo em casos excepcionais | Atendente | Conferência biométrica | Guarda no posto |

## 4. Bastidores em detalhe

**Verificações no atendimento.** O atendente confere identidade e documentos originais, confronta as informações do formulário, corrige dados quando necessário e coleta digitais e foto [1][4]. As demais condições dependem da pessoa [4][6]:

- situação eleitoral: alistamento para maiores de 18 anos; voto, justificativa ou multa para quem tem de 18 a 70 anos;
- serviço militar: homens de 19 a 45 anos;
- Justiça: não ser procurado nem estar impedido judicialmente de obter passaporte.

Não há descrição pública de quais bases são consultadas nem em que momento.

**Fabricação.** A CGU descreve um processo com impressão, duas etapas de crítica de qualidade, personalização, verificação, expedição, trituração do material inutilizado, guarda e remessa [9]. Para a PF, a Casa da Moeda também personaliza a caderneta. O dado é de 2016.

**Contrato.** A área de administração e logística da PF contrata a Casa da Moeda para confecção, personalização, distribuição e entrega [14]. A PF estima a quantidade conforme a demanda, sem fixar um total anual [9].

**Orçamento.** A produção depende de dotação autorizada. Em 2025, o serviço arrecadou R$ 720,4 milhões e teve custo apropriado de R$ 938,0 milhões [15].

**Erro na caderneta.** Se o erro é só do passaporte, o posto pede outra sem custo, em cerca de 3 dias úteis ou mais. Se veio da documentação, há nova taxa [4].

**Cancelamento.** O passaporte não retirado em 90 dias corridos é cancelado, com perda da taxa [1].

## 5. Fail points

1. **Sites intermediários que parecem oficiais (etapa 1).** Em um teste de 22/09/2024, três patrocinados apareciam acima do site oficial. Um usuário relatou ter pago R$ 149 sem saber que haveria outra cobrança [8]. Não há número de pessoas afetadas.
2. **Travamento do formulário (etapa 2).** Em enquete com 53 conselheiros, 36% relataram falha no sistema e 32% dificuldade com o formulário, sobretudo ao abrir e salvar [2]. É uma amostra pequena e anterior ao novo formulário.
3. **Conta Gov.br obrigatória (etapa 2).** Vale desde 14/12/2026, inclusive para menores [3]. O efeito de barrar pessoas é inferência, sem dados até agora.
4. **Demora na compensação (etapa 3).** O PIX é imediato. A página estima de 24 a 72 horas para a etapa [1].
5. **Pagamento não localizado (etapas 3 e 4).** O dinheiro sai, mas o agendamento não abre. Uma das causas é haver mais de um protocolo para o mesmo CPF [16].
6. **Unidade sem vagas (etapa 4).** A PF orienta procurar outra unidade [5]. A página estima de 1 a 15 dias úteis para a etapa [1]. Não há dado público por posto.
7. **Pendência de documento (etapa 5).** Pode exigir nova ida.
8. **Sistema indisponível (etapas digitais e atendimento).** O pedido é só digital desde 2009. Quem não tem urgência é orientado a tentar após 24 horas [17]. Em abril de 2024, a PF interrompeu o agendamento por precaução, após detectar tentativa de invasão. Os horários já marcados foram mantidos [11].
9. **Produção parada por orçamento (etapa 6).** Em 2017, cerca de 175 mil pedidos ficaram represados [18]. Em 2022, a confecção foi retomada em 24/12, após liberação orçamentária [4].
10. **E-mail que não chega ou não é lido (etapa 6).** A DPAS reconhece o problema, por filtros de spam e pouca leitura da caixa de entrada. Não há contrato para envio ao celular [2].
11. **Perda do prazo de 90 dias (etapa 7).** Quem não recebe o e-mail e não consulta o andamento pode perder a taxa.

## 6. Dados pessoais

O extrato do relatório de impacto publicado pela PF informa [13]:

- **Controlador e operador:** Polícia Federal.
- **Finalidade:** emitir documentos de viagem e melhorar a identificação de viajantes, com dados biográficos e biométricos.
- **Fundamento indicado:** art. 4º, inciso III, da LGPD, que trata de segurança pública e atividades de investigação.

O extrato não informa prazo de retenção nem o compartilhamento com a Casa da Moeda ou com o Gov.br. Como a Casa da Moeda personaliza a caderneta, ela precisa receber dados do titular. Essa é uma inferência: o modo de envio não está documentado.

## 7. O que o cidadão faz para contornar

Estas são condutas observadas ou previstas, não recomendações.

- **Procura vaga em outra cidade.** Precisa voltar lá para retirar.
- **Recupera o protocolo** pela consulta da PF [10]. Criar outro só é indicado no erro em que o anterior foi afetado por falha do sistema [4].
- **Paga um intermediário.** É opcional, não substitui a taxa oficial e o preenchimento pode ser feito pela própria pessoa.
- **Consulta o andamento** sem esperar o e-mail.

## 8. Normativos

- Decreto nº 5.978/2006: condições (art. 20), requerimento pessoal e entrega (art. 21), autorização para menores (art. 27).
- Lei nº 13.460/2017 e Lei nº 10.048/2000: direitos do usuário e prioridade.
- Instrução Normativa nº 173/2020, citada na página do serviço.
- Lei nº 5.895/1973: exclusividade da Casa da Moeda na fabricação de cadernetas para o governo.
- Lei nº 13.709/2018 (LGPD).

## 9. Pendências

- Texto da IN 270/2023, que o site da PF não entregou nas minhas tentativas.
- Integração entre Gov.br, formulário e SINPA.
- Bases consultadas nas verificações legais.
- Espera por vaga e modalidade de retirada em cada posto.
- Contratação das transportadoras e controle das cadernetas no transporte e no posto.
- Conciliação diária dos pagamentos.
- Efeito do novo formulário.

## 10. Fontes

1. Gov.br, "Obter passaporte", atualizado em 14/12/2026: https://www.gov.br/pt-br/servicos/obter-passaporte-comum-para-brasileiro
2. Ouvidoria da PF, Anexo VI, Divisão de Passaportes, 2021/2023: https://www.gov.br/pf/pt-br/canais_atendimento/ouvidoria/relatorios-do-conselho-de-usuarios/anexo-vi-dpas.pdf
3. PF, novo formulário, 14/12/2026: https://www.gov.br/pf/pt-br/assuntos/noticias/2026/12/pf-lanca-novo-formulario-de-solicitacao-de-passaporte-integrado-ao-gov.br
4. PF, dúvidas frequentes: https://www.gov.br/pf/pt-br/assuntos/passaporte/ajuda/duvidas_
5. PF, instruções de agendamento: https://www.gov.br/pf/pt-br/assuntos/passaporte/ajuda/duvidas_/agendamento/agendamento-opcoes
6. Decreto nº 5.978/2006: https://www2.camara.leg.br/legin/fed/decret/2006/decreto-5978-4-dezembro-2006-547404-normaatualizada-pe.html
7. Lei nº 5.895/1973: https://www.planalto.gov.br/ccivil_03/leis/l5895.htm
8. O Povo, 22/09/2024: https://www.opovo.com.br/noticias/brasil/2024/09/22/pf-monitora-sites-que-cobram-taxa-para-intermediar-obtencao-de-passaporte.html
9. CGU, Relatórios nº 201701440 e nº 201603183, exercício de 2016 (cópia hospedada por veículo de imprensa): https://jornalggn.com.br/wp-content/uploads/2022/08/Auditoria-CMB.pdf
10. PF, recuperar número do protocolo: https://www.gov.br/pf/pt-br/assuntos/passaporte/ajuda/duvidas_/protocolo/protocolo-recuperar-numero-de-protocolo
11. PF, nota de abril de 2024: https://www.gov.br/pf/pt-br/assuntos/noticias/2024/04/pf-investiga-tentativa-de-invasao-ao-sistema-da-instituicao
12. Canaltech, abril de 2024: https://canaltech.com.br/governo/agendamento-online-de-passaportes-ja-esta-disponivel-novamente-286949/
13. PF, extrato do relatório de impacto, "Obter Passaporte": https://www.gov.br/pf/pt-br/acesso-a-informacao/tratamento-de-dados-pessoais/ObterPassaporteextrato.pdf
14. PF, 2º aditivo ao Contrato nº 40/2022: https://www.gov.br/pf/pt-br/assuntos/licitacoes/2022/diretoria-de-administracao-e-logistica-policial-dlog/contratos/t2-ao-contrato-40-2022-cgad-e-casa-da-moeda-do-brasil/t2-c-40-2022-cgad-e-cmb-prorrogacao-2023-2024-com-publicacao-do-extrato-no-dou.pdf
15. PF, demonstrativo de receitas e despesas: https://www.gov.br/pf/pt-br/acesso-a-informacao/receitas-e-despesas/demonstrativo-emissao-de-passaportes
16. PF, pagamento não identificado, 25/09/2023: https://www.gov.br/pf/pt-br/assuntos/passaporte/documentacao/formulario/pagar-taxa/agendamento/pagamento-nao-identificado
17. PF, sistema indisponível: https://www.gov.br/pf/pt-br/assuntos/passaporte/duvidas?sistema-indisponivel
18. Folha Vitória, julho de 2017: https://www.folhavitoria.com.br/geral/pf-diz-que-175-mil-pedidos-de-passaporte-ficaram-represados/
