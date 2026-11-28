# Modelo de Domínio

## Entidades

| Entidade | Descrição |
|----------|-----------|
| **Organizacao** | Tenant principal do sistema (empresa/instituição) |
| **Usuario** | Usuários que acessam o sistema |
| **Projeto** | Projetos gerenciados dentro de uma organização |
| **Metodologia** | Templates de metodologia de gestão (ex: Scrum, Kanban) |
| **Etapa** | Fases que compõem uma metodologia |
| **Tarefa** | Unidades de trabalho dentro de projetos |
| **Status** | Estados possíveis para projetos e tarefas (da organização ou de um projeto) |
| **Papel** | Funções exercidas em projetos (da organização ou de um projeto) |
| **Comentario** | Comentários em tarefas (com suporte a respostas) |
| **CanvasVinculo** | Entidades referenciadas pelos nós do canvas de um projeto (derivada de `projetos.canvas_state`) |

---

## Diagramas

Fontes PlantUML em [`diagramas/`](diagramas/) (`.puml`), lidas do banco em 2026-11-27. Para regerar os PNG:
`docker run --rm -v "$PWD/docs/diagramas":/data -w /data plantuml/plantuml -tpng *.puml`

| Diagrama | Conteúdo |
|----------|----------|
| [Classes](diagramas/classes.png) | Models Eloquent, herança, traits e associações |
| [DER](diagramas/der.png) | Modelo entidade-relacionamento (notação de Chen) |
| [Relacional conceitual](diagramas/relacional-conceitual.png) | Entidades, atributos e cardinalidades |
| [Relacional lógico](diagramas/relacional-logico.png) | Tabelas, tipos, PK/FK e restrições do PostgreSQL |

### Classes

![Classes](diagramas/classes.png)

### DER

![DER](diagramas/der.png)

### Relacional conceitual

![Relacional conceitual](diagramas/relacional-conceitual.png)

### Relacional lógico

![Relacional lógico](diagramas/relacional-logico.png)

### Entidades Associativas

| Tabela | Relacionamento | Cardinalidade |
|--------|----------------|---------------|
| `organizacoes_usuarios` | Organizacao ↔ Usuario | N:M |
| `projetos_usuarios` | Projeto ↔ Usuario | N:M |

---

## Multi-tenancy

Todas as entidades (exceto Usuario, Organizacao e CanvasVinculo) estendem `OrganizacaoModel`, que aplica automaticamente um filtro global (`OrganizacaoScope`) baseado na organização do contexto atual. Isso garante isolamento de dados entre organizações.

`organizacao_id` é obrigatório e chave estrangeira (`RESTRICT`): excluir uma organização com usuários ou dados vinculados retorna 409.

Tarefa, Status, Papel e Comentario também são filtrados pelo projeto da sessão (`FiltersByProjeto`); Status e Papel com `projeto_id` nulo valem para a organização inteira.

## Canvas

Cada projeto tem um canvas (`projetos.canvas_state`, JSON). Os nós podem referenciar projeto, metodologia, etapa, tarefa, status, papel ou usuário; essas referências ficam em `canvas_vinculos`. Entidade referenciada não pode ser excluída (409) até ser desvinculada no canvas.
