# Onda Status de Rede

**Gestão de quedas de rede em massa numa operadora de telecom, construída na ServiceNow.**

Quando um equipamento de rede cai, o NOC declara a queda com um clique. A plataforma abre um Major Incident com todos os equipamentos afetados, liga a ele os chamados dos clientes da região, mostra o problema numa página de status pública e, quando a rede volta, encerra os chamados e avisa cada cliente por e-mail.

> Projeto de portfólio. A **Onda Telecom** é uma empresa fictícia; nomes, pessoas e números são inventados.

| Durante a queda | Depois da queda |
| --- | --- |
| ![Página de status durante a queda](docs/img/status-durante.png) | ![Página de status com todos os serviços funcionando](docs/img/status-depois.png) |

---

## O problema

Numa operadora, quando um roteador de agregação cai, dezenas de clientes ligam em poucos minutos. Cada atendente trata seu chamado isoladamente, ninguém sabe rápido quais bairros foram afetados, o cliente não tem onde consultar se a falha é geral e, quando a rede volta, os chamados são fechados um a um e muitos clientes nunca recebem aviso.

## O que a solução faz

```
NOC clica em "Declarar queda" no equipamento
        │
        ▼
Major Incident (P1) com o equipamento e todos os que dependem dele como CIs afetados
        │
        ├──► Chamados de rede dos clientes da região são ligados a ele automaticamente
        ├──► Página de status pública mostra região, serviços afetados, previsão e mensagem
        │
        ▼
NOC resolve o Major Incident
        │
        ├──► Chamados filhos são resolvidos juntos
        ├──► Equipamento volta para Operational
        └──► Cada cliente recebe um e-mail avisando que o serviço voltou
```

## Histórias de usuário

| ID | História | Como foi atendida |
| --- | --- | --- |
| US01 | CMDB da rede por região | Classes OLT e ERB, hierarquia de localizações, relacionamentos e camada CSDM |
| US02 | Declarar a queda | UI Action + Script Include que abre o Major Incident e calcula os CIs afetados |
| US03 | Vínculo automático dos chamados | Business Rule que liga o chamado do cliente ao Major Incident da região dele |
| US04 | Previsão de retorno | Campos novos no incidente, editáveis só pelo `major_incident_manager` (ACL) |
| US05 | Página de status | Widget no Service Portal `/onda`, pública e sem dados internos |
| US06 | Fechamento em cascata | Cascata de fábrica da plataforma + Business Rule que devolve o equipamento para Operational |
| US07 | Aviso ao cliente | Evento + notificação por e-mail, um aviso por cliente |
| US08 | Qualidade | Suíte ATF com 4 testes e versionamento no GitHub |

---

## Modelo de dados (CMDB e CSDM)

![Mapa de dependências da Zona Norte](docs/img/mapa-dependencias.png)

```
Serviço de negócio      Internet Fibra Residencial · Telefonia Móvel
        │ (oferta por região)
Oferta de serviço       Internet Fibra – Zona Norte · Telefonia Móvel – Zona Leste · ...
        │ depende de
Grupo dinâmico de CIs   Acesso Zona Norte · Acesso Zona Leste  (por consulta: Location.Parent)
        │ contém
OLTs e ERBs             OLT-ZN-01 · OLT-ZN-02 · ERB-ZN-01 · OLT-ZL-01 · ERB-ZL-01
        │ depende de
Roteador de agregação   RT-AGG-ZN-01 · RT-AGG-ZL-01
        │ depende de
Roteador de núcleo      RT-CORE-SP-01
```

| Elemento | Tabela |
| --- | --- |
| OLT (fibra), classe nova | `x_1863045_onda_sta_cmdb_ci_olt`, estende `cmdb_ci_netgear` |
| ERB (antena 4G/5G), classe nova | `x_1863045_onda_sta_cmdb_ci_erb`, estende `cmdb_ci_netgear` |
| Roteadores | `cmdb_ci_ip_router` |
| Serviço de negócio / Oferta | `cmdb_ci_service_business` / `service_offering` |
| Grupo dinâmico | `cmdb_ci_query_based_service` + CMDB Group com consulta por classe e região |
| Região | Nível 2 da hierarquia de `cmn_location` (Grande São Paulo > Zona Norte > Santana) |

**Identificação (IRE):** OLT e ERB herdam a regra de Hardware. Os dados fictícios não têm número de série nem MAC, então a identificação acontece pelo nome; por isso a nomenclatura é padronizada (tipo-região-número).

---

## Componentes do app

Escopo: `x_1863045_onda_sta` (Onda Status de Rede).

| Tipo | Nome | Papel |
| --- | --- | --- |
| Script Include | `OndaQuedaUtils` | Toda a regra de negócio: declarar queda, CIs afetados, região, vínculo dos chamados, encerramento |
| Script Include (Global) | `OndaStatusPublicoGlobal` | Leitura pública dos Major Incidents para a página de status (ver decisões técnicas) |
| UI Action | Declarar queda | Botão no formulário de Network Gear, só para o grupo NOC Onda |
| Business Rule | Onda - Vincular chamado ao Major Incident | `before insert` no incidente (US03) |
| Business Rule | Onda - Encerrar queda | `after update` quando o Major Incident vai para Resolved (US06, US07) |
| Campos | Previsão de retorno, Mensagem pública | No incidente, aba Major Incident |
| ACL | write nos dois campos | Só `major_incident_manager` |
| Evento | `x_1863045_onda_sta.servico_normalizado` | Um por cliente quando a queda é resolvida |
| Notificação | Onda - Serviço normalizado | E-mail ao cliente, sem notas internas |
| Widget | Onda - Status da Rede (`onda_status_rede`) | Página de status |
| Portal / Página | `/onda` / `onda_status` | Portal público com tema próprio |
| Tema | Onda Telecom | Identidade visual (amarelo e grafite) e cabeçalho |
| Import Sets | Onda Import Roteadores, OLTs, ERBs | Carga dos equipamentos com Transform Maps |
| ATF | 4 testes + suíte | Testes automatizados das histórias |

---

## Decisões técnicas

- **Usar a plataforma antes de escrever código.** O plugin Major Incident Management, o campo `parent_incident` e a cascata de fábrica que resolve os filhos foram reaproveitados. O código cobre só o que a plataforma não faz.
- **Região pela hierarquia de localizações**, sem campo novo. Serve para equipamentos e clientes ao mesmo tempo.
- **Regiões afetadas calculadas pelos CIs afetados**, não pelo título do incidente. Uma queda no núcleo afeta automaticamente todas as regiões que dependem dele.
- **Aviso ao cliente por evento**, não por notificação direta no registro. Assim o e-mail não depende da ordem em que a plataforma resolve os filhos, e um cliente com dois chamados recebe um aviso só.
- **Página de status só com dados públicos.** O widget nunca envia número de incidente, equipamentos, clientes ou notas internas ao navegador.
- **Importação com `coalesce` pelo nome e `reject` em localização desconhecida.** Reprocessar não duplica CIs, e um erro de digitação não cria localização falsa. Em produção, a carga para a CMDB passaria pelo IRE (IntegrationHub ETL).
- **Um componente no escopo Global, por exigência da plataforma.** Ver o segundo bug abaixo.
- **Reaproveitar antes de criar.** A plataforma já tem uma classe OLT (`cmdb_ci_optical_line_terminal`). Num projeto real ela seria estendida ou reutilizada; aqui a classe própria foi criada para demonstrar o CI Class Manager.

## Bugs encontrados e corrigidos

| Sintoma | Causa | Correção |
| --- | --- | --- |
| Um chamado novo era ligado a uma queda que já tinha sido resolvida | Na ServiceNow, um incidente *Resolved* continua com `active = true` até ser fechado | As buscas por Major Incident excluem os estados Resolved, Closed e Canceled. Virou teste no ATF |
| O visitante sem login via "todos os serviços funcionando" durante uma queda | A Business Rule de fábrica *incident query* esconde incidentes de quem não tem o papel itil | Leitura com `setWorkflow(false)`, devolvendo só campos públicos |
| `setWorkflow` bloqueado: *cross-scope access policy* | O método só pode ser chamado no mesmo escopo da tabela (`incident` é Global) | A leitura foi para o Script Include `OndaStatusPublicoGlobal`, no escopo Global e não chamável pelo navegador |
| A OLT do Tatuapé foi rejeitada na importação | Acento lido com codificação errada; o `reject` funcionou e barrou a linha | Valor corrigido e import set reprocessado, sem duplicar as OLTs já carregadas |
| Raio de cobertura das ERBs veio vazio | O Auto Map só liga colunas de mesmo nome | Campo ligado no Mapping Assist e import reprocessado |

---

## Testes automatizados (ATF)

![Resultado da suíte ATF](docs/img/atf-suite.png)

Suíte **Onda Status de Rede - Suíte completa**: 4 testes, todos aprovados. Os dados criados pelos testes são desfeitos pelo ATF no fim.

| Teste | Verifica |
| --- | --- |
| US02 Declarar queda | Major Incident aceito, P1, grupo NOC Onda, 4 CIs afetados, roteador Non-Operational, sem duplicar |
| US03 Vínculo dos chamados | Liga o chamado da região afetada; não liga outra região, cliente sem localização, outra categoria nem queda já resolvida |
| US04 ACL da previsão | Atendente itil não edita previsão nem mensagem pública, mas edita os outros campos |
| US06 e US07 Encerramento | Roteador volta para Operational, filho resolvido, um único aviso por cliente |

Há também um teste visual (**Demo visual Declarar queda**) que abre o roteador, clica em *Declarar queda* e valida o incidente no Client Test Runner.

---

## Como instalar numa instância

1. **Plugin:** ative *Incident Management - Major Incident Management* (`com.snc.incident.mim`).
2. **App:** no Studio, use *Import from Source Control* com este repositório.
3. **Componente global:** com o seletor de aplicação em *Global*, crie o Script Include `OndaStatusPublicoGlobal` com o conteúdo de [`global/OndaStatusPublicoGlobal.js`](global/OndaStatusPublicoGlobal.js) (*Accessible from: All application scopes*; *Glide AJAX enabled* desmarcado).
4. **Dados:**
   - Crie a hierarquia de localizações: Grande São Paulo > Zona Norte (Santana, Tucuruvi), Zona Leste (Tatuapé, Mooca) e Data Center Onda.
   - Importe as planilhas de [`dados/`](dados/) pelos Transform Maps do app.
   - Crie os relacionamentos *Depends on::Used by* (OLT/ERB → agregação → núcleo), os serviços de negócio, as ofertas por região e os grupos dinâmicos.
   - Crie o grupo **NOC Onda** e coloque seu usuário nele.
5. **Testes:** em *ATF > Properties*, habilite a execução de testes e rode a suíte.

## Estrutura do repositório

```
├── (arquivos do app)     gerados pelo Source Control da ServiceNow
├── global/               Script Include que precisa ficar no escopo Global
├── dados/                planilhas de importação dos equipamentos (fictícios)
└── docs/img/             prints do projeto
```

## Próximos passos

- Fix Script para criar localizações, relacionamentos e camada CSDM automaticamente numa instância nova.
- Reabrir o Major Incident deveria devolver o equipamento para Non-Operational.
- Alarmes automáticos com Event Management no lugar do botão manual.
- Previsão de retorno também no e-mail de abertura da queda, e envio por SMS.

---

**Autor:** Ryan de Oliveira, Desenvolvedor ServiceNow (CSA e CAD) · [GitHub](https://github.com/Natch01)
