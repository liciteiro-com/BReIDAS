# Caminhos do órgão público para credenciais verificáveis (dezembro de 2026)

Lista dos pedidos que um órgão público brasileiro faz para emitir, conferir e ancorar documentos verificáveis com a infraestrutura que já existe: Rede GOV.BR, Login e Assinatura gov.br, certificado ICP-Brasil, Vio (Serpro), Conecta gov.br e Rede Blockchain Brasil. Para cada pedido: quem pode pedir, base normativa, passo a passo, documentos, custo e prazo, com links oficiais.

Só material público. Marcas: [confirmado: fonte] quando a página oficial diz; [inferido] quando é leitura nossa; NÃO VERIFICADO quando falta conferir. Várias páginas do gov.br foram lidas em cópias de dezembro de 2026: confira o link antes de usar. Correções são bem-vindas por issue.

| # | Pedido | Quem pede | Custo |
|---|---|---|---|
| 0 | Rede GOV.BR | estado ou município | grátis |
| 1 | Login gov.br | órgão público, por agente público | grátis |
| 2 | Assinatura eletrônica avançada gov.br | o mesmo, depois do item 1 | grátis |
| 3 | Certificado ICP-Brasil (e-CNPJ e de equipamento) | o órgão, numa AR de AC credenciada | baixo, varia |
| 4 | Vio Encode (Serpro) | órgão público emissor | teste grátis; produção por faixa |
| 5 | Conecta gov.br | órgão público | NÃO VERIFICADO |
| 6 | Rede Blockchain Brasil | órgão público, como parceiro | sem taxa de adesão |

## 0. Adesão à Rede GOV.BR (Rede Nacional de Governo Digital)

- **Para que serve:** é pré-requisito para um município pedir o Login e a Assinatura gov.br. [confirmado: página do serviço de integração, cópia de 02/12/2026: "Municípios precisam ter aderido à Rede Nacional de Governo Digital antes de solicitar"]
- **Quem pede:** o município ou estado, por um servidor público logado. [confirmado: passo a passo SGD/MGI, jul/2023]
- **Base normativa:** Lei 14.129/2021 (Lei do Governo Digital), que cria a Rede Nacional de Governo Digital. Artigo exato: NÃO VERIFICADO.
- **Passo a passo** [confirmado: "Passo a passo adesão município", SGD/MGI]:
  1. Entrar em https://plataforma.rede.gov.br/ com a conta gov.br ou o certificado digital de pessoa física.
  2. Informar o município e a UF e marcar que é servidor público.
  3. Receber o código por SMS ou pelo aplicativo gov.br e digitar.
  4. Pronto: a plataforma mostra a confirmação e o termo de adesão assinado, para baixar.
- **Documentos:** nenhum anexo; o termo é assinado na própria plataforma.
- **Custo:** grátis [inferido: nada é cobrado no passo a passo]. **Prazo:** na hora.
- **Links:** https://gov.br/redegovbr · https://www.gov.br/governodigital/pt-br/estrategias-e-governanca-digital/rede-nacional-de-governo-digital/passo-a-passo-adesao-municipio.pdf

## 1. Login gov.br no sistema do órgão (Conta gov.br / Login Único)

- **Para que serve:** o servidor (pregoeiro, agente de contratação) e o representante da empresa entram com a conta gov.br; o pedido de conferência sai identificado.
- **Quem pede:** órgãos da administração direta, autárquica e fundacional e empresas públicas da União, estados e municípios, por agente público ou gestor do serviço com conta gov.br prata ou ouro. Só é aceito sistema que seja serviço público com benefício à sociedade. [confirmado: página do serviço de integração]
- **Base normativa:** Portaria SGD/MGI nº 7.076, de 02/10/2024 (diretrizes e padrões do ecossistema de identidade digital) [confirmado: citada na página de gestores; conteúdo NÃO VERIFICADO]; Lei 14.129/2021.
- **Passo a passo** [confirmado: página do serviço de integração]:
  1. Abrir a solicitação: http://solicitacao.servicos.gov.br/processos/iniciar?codServico=13119 (uma solicitação por produto).
  2. Preencher dados do solicitante, do órgão e as informações técnicas para a credencial de **homologação**.
  3. Um gerente de projeto da Diretoria de Identidade Digital analisa e pode pedir ajustes.
  4. Com a credencial, a TI desenvolve, avisa que está pronta e manda os dados técnicos para a credencial de **produção** (roteiro técnico: https://acesso.gov.br/roteiro-tecnico/).
  5. O órgão põe em produção, informa a data e encerra a demanda.
- **Documentos:** só o formulário. Campos técnicos exatos (URLs de retorno etc.): NÃO VERIFICADO, conferir no formulário.
- **Custo:** grátis para órgãos públicos de todos os poderes. [confirmado] **Prazo:** não informado; avisos por e-mail a cada passo.
- **Contato:** integracaoid@gestao.gov.br (a página também mostra integracaoid@economia.gov.br; conferir).
- **Depois de pronto:** mudanças pelo serviço de pós-integração.

## 2. Assinatura eletrônica avançada gov.br no sistema do órgão

- **Para que serve:** o servidor assina, dentro do sistema, o pedido de conferência e outros atos, com a conta gov.br, sem token.
- **Quem pede:** o mesmo do item 1. **Exige o Login gov.br integrado antes.** [confirmado]
- **Base normativa:** Decreto 10.543/2020 (assinaturas eletrônicas na administração federal) [confirmado: citado na página da assinatura]; Lei 14.063/2020, art. 4º, II (assinatura avançada) [inferido: classificação da assinatura gov.br como avançada vem do próprio nome do produto]. Para estados e municípios, cada ente define o nível mínimo em norma própria (Lei 14.063, art. 5º) [inferido].
- **Passo a passo:** mesma solicitação do item 1, escolhendo o produto "Assinatura Eletrônica Avançada"; manual técnico em https://manual-integracao-assinatura-eletronica.servicos.gov.br/pt-br/latest/
- **Custo:** grátis. **Prazo:** não informado.
- **Atenção:** a assinatura gov.br é de pessoa física (o servidor). Documento emitido pelo órgão continua assinado com o certificado ICP-Brasil do órgão (item 3).

## 3. Certificado ICP-Brasil do órgão (e-CNPJ e certificado de equipamento)

- **Para que serve:** (a) e-CNPJ do órgão para assinar certidões e outros documentos que emite; (b) certificado de equipamento (servidor) para o Vio Encode, que exige esse certificado [confirmado: loja Serpro, Vio gera QR code].
- **Quem pede:** o órgão, pelo seu representante legal, numa Autoridade de Registro de AC credenciada pelo ITI. [confirmado: carta de serviços gov.br "Obter certificação digital" diz que órgãos públicos de todas as esferas podem usar]
- **Base normativa:** MP 2.200-2/2001; Lei 14.063/2020, art. 4º, III (assinatura qualificada); DOC-ICP-04 (requisitos de identificação).
- **Passo a passo** [inferido a partir da carta de serviços e do processo de AR]:
  1. Escolher o tipo: e-CNPJ A1 (arquivo, 1 ano) ou A3 (token, até 5 anos); e certificado de equipamento, se for usar Vio Encode.
  2. Comprar (para órgão: compra direta de baixo valor ou ata vigente; Lei 14.133, art. 75, II) [inferido].
  3. Validação com o representante legal, presencial ou por videoconferência (45 a 60 minutos para pessoa jurídica) [confirmado: carta de serviços, modelo Serpro].
  4. Emitir e instalar.
- **Documentos** [inferido, a conferir no DOC-ICP-04 e na AR]: ato de criação ou lei do órgão; ato de nomeação do representante legal; documento de identidade e CPF dele; cartão CNPJ.
- **Custo:** baixo, varia por AC e modelo. Valor: NÃO VERIFICADO. **Prazo:** cerca de 2 dias úteis [confirmado: carta de serviços, modelo Serpro].

## 4. Vio Encode (Serpro): QR seguro nas certidões do órgão

- **Para que serve:** a certidão sai com um QR assinado que qualquer pessoa confere no app Vio, mesmo sem internet; quem confere em sistema lê com o Vio Decoder.
- **Quem pede:** só órgãos públicos dos três poderes e entidades autorizadas que emitem documento próprio. [confirmado: notícia Serpro 2021; loja Serpro] Empresa privada não gera QR; só lê (Decoder).
- **Base normativa:** contratação do Serpro (empresa pública federal). Para o órgão contratar sem licitação, o caminho usual é a Lei 14.133, art. 75, IX [inferido: PRECISA DE VALIDAÇÃO JURÍDICA].
- **Passo a passo** [confirmado: loja Serpro, página "Vio gera QR code"]:
  1. **Formulário:** pedir na loja (https://loja.serpro.gov.br/viogeraqrcode), preencher o contrato de adesão e apresentar o **certificado digital de equipamento** (item 3).
  2. **Contratação:** um analista comercial do Serpro entra em contato, tira dúvidas e manda o contrato de adesão.
  3. **Licença:** primeiro, acesso ao ambiente de teste e homologação; depois da assinatura, produção, e o órgão começa a emitir QR.
- **Documentos:** contrato de adesão e certificado de equipamento. Outros: NÃO VERIFICADO.
- **Custo:** teste e homologação grátis; cobrança só depois do primeiro acesso em produção; tabela por quantidade de documentos emitidos por mês; pós-pago; sem taxa de adesão; cancelamento sem multa. [confirmado: loja Serpro] Valores: NÃO VERIFICADO (só por proposta).
- **Prazo:** NÃO VERIFICADO.
- **Exemplos de quem já usa:** CNH, CRLV Digital, ATPV-e e placas de identificação veicular. [confirmado: notícia Serpro 2021]

### Quem lê o QR (Vio Decoder): regras do Senatran

Base: **Portaria Senatran nº 139, de 20/02/2025**, que "disciplina o acesso aos dados dos sistemas e subsistemas informatizados da Secretaria Nacional de Trânsito" e revogou a Portaria 922/2022 (art. 68) [confirmado: texto reproduzido em grupootimiza.com.br; conferir no DOU]. O que ela pede de pessoa jurídica privada:

- **Requisitos (art. 22):** CNPJ ativo; **e-CNPJ ICP-Brasil**; responsável técnico com curso superior adequado; canal permanente com os titulares dos dados; maturidade em segurança da informação ou certificação **ISO/IEC 27001**; **contrato com o Serpro**; **contrato com uma Gerenciadora de Consentimento e Ciência (GCC)** credenciada (art. 13: cuida da ciência do titular sempre e do consentimento quando a lei exigir).
- **Documentos (art. 26, §1º):** contrato social com alterações; identidade e CPF do representante e do responsável técnico; comprovante de endereço da sede; contatos; encarregado de dados (se pedir dado restrito); descrição da atividade; **política de privacidade e termos de uso**; **TCMS** assinado; certidões "nada consta" do CEIS, do TCU e do cadastro de improbidade.
- **Plataforma (art. 25):** só pelo **Credencia**, com o e-CNPJ do próprio requerente; cada pedido gera processo no SEI.
- **Prazos:** parecer técnico preliminar em até **60 dias** (art. 30); 30 dias para corrigir pendências (art. 32); parecer final em 30 dias (art. 36); depois de aprovado, **60 dias para contratar** os operadores (Serpro, GCC), senão a aprovação cai (art. 37).
- **Validade:** sem prazo, mas precária e revogável (art. 38); 12 meses sem consultas pode levar à revogação (art. 40).
- **Acesso direto x indireto (art. 6º):** direto é para consumo próprio, com relação com o titular; indireto é para produtos de terceiros e depende de autorização dos anuentes (art. 28). A "validação de dados" (art. 6º, XIV) tem prioridade sobre o acesso a dado bruto (art. 18, §2º). A portaria não fala de Vio nem de QR Code.
- **Órgãos públicos (art. 22, §3º):** seguem normativo específico, manual técnico-operacional da Senatran ou acordo; a lista do art. 26 é para privados.

## 5. Conecta gov.br: consultar dados na fonte

- **Para que serve:** o sistema do órgão confere na fonte, por API, CNPJ, CND da Receita, CADIN e outros, sem pedir papel à empresa.
- **Quem pede:** órgão público, pelo dirigente de TI e pelo responsável técnico, que assinam a solicitação. [confirmado: guia de adesão v2.0] Disponível para municípios depende da API: no catálogo, "CNPJ – Consulta de Empresas" e "CND – Consulta Certidão Negativa de Débitos" aparecem para federal e estadual; "CADIN" aparece também para municipal; "Consulta Dívida Ativa da União" (PGFN) e "WSDenatran" só federal. [confirmado: catálogo, cópia de 20/12/2026] SICAF, CEIS/CNEP, CRF/FGTS, CNDT e Juntas não estavam no catálogo.
- **Base normativa:** Decreto 13.201/2026 (governança no compartilhamento de dados; revogou o Decreto 10.046/2019 em 09/12/2026) e LGPD [inferido: não citados nas páginas lidas].
- **Passo a passo** [confirmado: guia "Solicitação de novas adesões" v2.0 e página "Acessar os serviços do Conecta"]:
  1. Escolher a API no catálogo: https://www.gov.br/conecta/catalogo/
  2. Entrar no Gerenciador de API (https://gestor.conectagov.estaleiro.serpro.gov.br/) → Solicitações de Adesão → Nova solicitação.
  3. Preencher: dirigente de TI, responsável técnico, volumetria anual estimada e finalidade (no modelo da plataforma); anexar os documentos que a API exigir (a plataforma dá o modelo).
  4. Liberar para assinatura e assinar (código gov.br ou certificado). Isso gera o **DSI** (Documento de Solicitação de Interoperabilidade).
  5. Acompanhar: Recusada (corrigir), Aprovada, Deferida (acesso liberado, aviso por e-mail). Gerar as chaves (manual do recebedor: https://gerenciador-conecta.readthedocs.io/manual_recebedor_dados.html).
- **Custo:** NÃO VERIFICADO (algumas APIs, como a WSDenatran, dependem de contratação com o Serpro). **Prazo:** NÃO VERIFICADO.
- **Contato:** conecta@gestao.gov.br

## 6. Rede Blockchain Brasil (RBB): âncora pública

- **Para que serve:** o órgão emissor grava o **hash** de cada certidão (nunca o dado pessoal) numa rede pública que qualquer um audita, inclusive no explorer do TCU.
- **Quem pede:** órgão público, entidade sem fins lucrativos ou estatal. Para uma prefeitura, o natural é entrar como **parceiro** (grava, não precisa manter nó validador). [confirmado: README do RBBNet; parceiro como escolha: inferido] Empresa privada com fins lucrativos não aparece entre os partícipes.
- **Base normativa:** Acordo de Cooperação BNDES–TCU de 12/04/2022 e Regulamento da RBB. [confirmado]
- **Passo a passo** [confirmado: roteiro de adesão, github.com/RBBNet/rbb]:
  1. Preencher o **Termo de Adesão** (modelo no repositório), dizendo se é parceiro ou associado e quem são os representantes.
  2. **Termo de Confidencialidade** de cada representante (pode ir depois).
  3. Documentos do órgão: lei ou ato de criação e regimento; ato de nomeação do representante legal; para estado e município, Lei Orgânica com emendas, CND ou CPEND e CRP.
  4. Assinar com ICP-Brasil ou gov.br e mandar para **rbb@bndes.gov.br**.
  5. Aprovação pelo Comitê Executivo; depois, ligar o nó pelo roteiro técnico.
- **Custo:** o roteiro não cita taxa; a infraestrutura do nó é do órgão [inferido]. **Prazo:** NÃO VERIFICADO.
- **Link:** https://github.com/RBBNet/rbb/blob/master/roteiro_adesao.md

## Fontes

- Serviço de integração aos produtos de identidade digital gov.br: https://www.gov.br/governodigital/pt-br/estrategias-e-governanca-digital/transformacao-digital/servico-de-integracao-aos-produtos-de-identidade-digital-gov.br (cópia de 02/12/2026)
- Identidade digital para gestores públicos: https://www.gov.br/governodigital/pt-br/identidade/identidade-digital-para-gestores-publicos (cópia de 16/12/2026)
- Assinatura eletrônica gov.br: https://www.gov.br/governodigital/pt-br/identidade/assinatura-eletronica (cópia de 20/12/2026)
- Passo a passo adesão do município à Rede GOV.BR: https://www.gov.br/governodigital/pt-br/estrategias-e-governanca-digital/rede-nacional-de-governo-digital/passo-a-passo-adesao-municipio.pdf
- Conecta gov.br, acessar os serviços: https://www.gov.br/governodigital/pt-br/infraestrutura-nacional-de-dados/interoperabilidade/conecta-gov.br/acessar-os-servicos-do-conecta (cópia de 11/12/2026)
- Conecta, guia de novas adesões v2.0: https://www.gov.br/governodigital/pt-br/infraestrutura-nacional-de-dados/interoperabilidade/conecta-gov.br/guias-e-manuais/conecta_gov_br_guia_-_solicitacao_de_novas_adesoes_v2_0.pdf (cópia de 10/11/2026)
- Catálogo de APIs: https://www.gov.br/conecta/catalogo/ (cópia de 20/12/2026)
- Loja Serpro, Vio gera QR code: https://loja.serpro.gov.br/en/viogeraqrcode
- Serpro, Vio para emissão e validação (2021): https://serpro.gov.br/menu/noticias/noticias-2021/vio-emissao-validacao-de-documentos
- Obter certificação digital (gov.br): https://www.gov.br/pt-br/servicos/obter-certificacao-digital (cópia de 21/12/2026)
- RBB, roteiro de adesão: https://github.com/RBBNet/rbb/blob/master/roteiro_adesao.md
- Portaria Senatran 139/2025 (texto reproduzido, conferir no DOU): https://grupootimiza.com.br/legislacao/portaria-senatran-139-2025/ (revogou a 922/2022: https://grupootimiza.com.br/legislacao/portaria-senatran-no-922-de-20-07-2022/)
