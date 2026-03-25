# Studio Hall Pagamento — Wiki

Bem-vindo à wiki do projeto **Studio Hall Pagamento**, um sistema de gestão de funcionários e folha de pagamento desenvolvido com Ruby on Rails 8.

---

## Visão Geral

O Studio Hall Pagamento é uma aplicação web para gerenciamento de funcionários e cálculo de pagamentos. O sistema suporta dois regimes de contratação — CLT e Freelancer — com funcionalidades distintas para cada tipo.

**Principais funcionalidades:**
- Cadastro e edição de funcionários (CLT e Freelancer)
- Registro de múltiplos telefones, contas bancárias e chaves PIX por funcionário
- Controle de ponto via time punches
- Cálculo automático de horas trabalhadas e pagamentos
- Relatórios de pagamento por período
- Autenticação e controle de acesso por perfil (Admin e Funcionário)

---

## Arquitetura e Decisões Técnicas

### Stack

| Camada | Tecnologia |
|--------|-----------|
| Backend | Ruby on Rails 8.1 |
| Banco de dados | PostgreSQL |
| Frontend | Tailwind CSS + Hotwire (Turbo + Stimulus) |
| Componentização | ViewComponent |
| Servidor | Puma |
| Assets | Propshaft + Importmap |

### Padrões adotados

**Service Objects** — a lógica de negócio é extraída dos controllers para services organizados por módulo:
```
app/services/
├── register/         # Cadastro de funcionários, telefones, bancos e pix
│   ├── employee_records.rb
│   ├── phone.rb
│   ├── pix_key.rb
│   └── bank.rb
└── payroll/          # Cálculo de horas e pagamentos
    ├── hours_calculator.rb
    └── payment.rb
```

**ViewComponents** — elementos de UI reutilizáveis são encapsulados em components:
```
app/components/
├── navbar_component.rb
├── data/
│   └── employee_data_component.rb
└── pages/
    └── page_title_component.rb
```

**Enums com integer** — tipos de contrato e perfis de usuário usam enum com integer no banco, seguindo a convenção Rails:
```ruby
enum :contract_type, { freelancer: 0, clt: 1 }
enum :role, { employee: 0, admin: 1 }
```

**Autenticação nativa** — autenticação implementada com `has_secure_password` do Rails sem gems externas, usando `Current.user` para acesso global ao usuário logado.

### Modelo de dados

```
users
├── has_one :employee
└── has_many :sessions

employees
├── belongs_to :user
├── has_many :phones
├── has_many :pix_keys
├── has_many :banks
└── has_many :time_punches
```

---

## Guia de Contribuição

### Branches

O projeto segue o padrão de branches:

| Branch | Descrição |
|--------|-----------|
| `main` | Produção |
| `develop` | Branch principal de desenvolvimento |
| `feature/*` | Novas funcionalidades |
| `fix/*` | Correções de bugs |

Sempre crie sua branch a partir de `develop`:
```bash
git checkout develop
git pull origin develop
git checkout -b feature/nome-da-funcionalidade
```

### Commits

O projeto segue o padrão **Conventional Commits**:

```
feat: add employee registration form
fix: correct nil hourly_rate on payment calculation
refactor: extract navbar to view component
chore: add new columns to employees table
```

Tipos disponíveis: `feat`, `fix`, `refactor`, `chore`, `docs`, `style`, `test`.

### Pull Requests

- Sempre abra PR para `develop`, nunca diretamente para `main`
- Descreva o que foi feito e por quê
- Referencie a issue relacionada se houver

### Rodando os testes antes de abrir PR

```bash
bundle exec rspec
bundle exec rubocop
bundle exec brakeman
```

---

## Páginas da Wiki

| Página | Descrição |
|--------|-----------|
| [Home](Home) | Esta página |
| [Instalação](Instalação) | Como configurar o ambiente |
| [Models](Models) | Documentação dos models e associações |
| [Services](Services) | Documentação dos service objects |
| [Components](Components) | Documentação dos ViewComponents |
| [Rotas](Rotas) | Mapa de rotas da aplicação |
