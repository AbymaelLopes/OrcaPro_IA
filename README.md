# OrçaPro — Gerador e Gerenciador de Orçamentos

Aplicação web **single-file** (HTML, CSS e JavaScript puro) para criação, gerenciamento e exportação de orçamentos em A4, integrada ao **Supabase** (Auth, Database com RLS e Storage).

---

## Funcionalidades

- **Autenticação com Supabase Auth**: login, criação de conta, recuperação de senha e logout.
- **Dashboard**: KPIs (criados, enviados, aprovados, pendentes e valor total), distribuição por status, taxa de conversão e tabela de orçamentos recentes com filtros.
- **Editor split-screen em tempo real**:
  - Dados do orçamento (número, emissão, validade, prazo, forma de pagamento e status).
  - Dados do cliente com seleção rápida de clientes cadastrados.
  - Itens com **data de solicitação individual**, descrição, quantidade, unidade, valor unitário, desconto por item (`R$` ou `%`) e importação do catálogo.
  - Desconto geral (`R$` ou `%`), taxas adicionais, frete, observações e opção de linha para assinatura.
  - Pré-visualização A4 ao vivo com 3 modelos: **Moderno**, **Clássico** e **Executivo**.
  - Salvamento automático (com debounce) ao editar orçamentos já salvos e salvamento manual para novos registros.
- **Exportação e compartilhamento**: gerar PDF (A4), imprimir e enviar resumo via WhatsApp.
- **Meus Orçamentos**: busca, filtros por status e período, alteração rápida de status, duplicação e exclusão.
- **Clientes**: CRUD completo salvo em `public.clients`.
- **Produtos e Serviços**: CRUD completo salvo em `public.catalog_items`.
- **Configurações e Identidade Visual**: dados da empresa, cor principal da marca (aplicada na interface e nos PDFs) e upload/remoção de logomarca no bucket `logos`.
- **Migração opcional**: se existirem dados antigos no `localStorage` (`orcapro_saas_v1`), exibe um aviso em **Configurações** para importá-los para o Supabase.

---

## Tecnologias

- **HTML5 / CSS3 / JavaScript puro** (sem etapa de build e sem backend próprio)
- **Tailwind CSS** (CDN)
- **Lucide Icons** (CDN)
- **html2pdf.js** (CDN)
- **@supabase/supabase-js v2** (CDN)

---

## Estrutura do Projeto

```text
OrcaPro_IA/
├── index.html                  # Aplicação completa (UI, estilos, lógica e integração Supabase)
├── supabase-config.example.js  # Modelo de configuração do Supabase (versionado)
├── supabase-config.js          # Suas credenciais locais do Supabase (ignorado no .gitignore)
├── .gitignore                  # Mantém supabase-config.js fora do Git
└── README.md                   # Documentação e guia de configuração
```

---

## Como Configurar o Supabase

### 1. Criar as tabelas e políticas RLS

No painel do Supabase, abra o **SQL Editor** e execute:

```sql
-- Configuração / identidade visual da empresa
create table if not exists public.company_settings (
  user_id uuid primary key references auth.users(id) on delete cascade,
  company_name text not null default '',
  trade_name text default '',
  tax_id text default '',
  phone text default '',
  whatsapp text default '',
  email text default '',
  address text default '',
  social_links text default '',
  brand_color text not null default '#2563eb',
  logo_url text,
  updated_at timestamptz not null default now()
);

-- Clientes
create table if not exists public.clients (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  name text not null,
  tax_id text default '',
  phone text default '',
  email text default '',
  address text default '',
  created_at timestamptz not null default now()
);

-- Produtos e serviços
create table if not exists public.catalog_items (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  name text not null,
  description text default '',
  unit text not null default 'un',
  unit_price numeric(12,2) not null default 0,
  created_at timestamptz not null default now()
);

-- Orçamentos (itens armazenados em JSONB, incluindo requestDate por item)
create table if not exists public.quotes (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  quote_number text not null,
  issue_date date not null default current_date,
  valid_until date,
  delivery_time text default '',
  payment_method text default '',
  status text not null default 'Rascunho',
  template text not null default 'modern',
  client_id uuid references public.clients(id) on delete set null,
  client_snapshot jsonb not null default '{}'::jsonb,
  items jsonb not null default '[]'::jsonb,
  discount_type text not null default 'percent',
  discount_value numeric(12,2) not null default 0,
  extra_fees numeric(12,2) not null default 0,
  shipping numeric(12,2) not null default 0,
  notes text default '',
  total numeric(12,2) not null default 0,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

-- Row Level Security (RLS)
alter table public.company_settings enable row level security;
alter table public.clients enable row level security;
alter table public.catalog_items enable row level security;
alter table public.quotes enable row level security;

create policy "owner_company_settings" on public.company_settings
  for all using (auth.uid() = user_id) with check (auth.uid() = user_id);

create policy "owner_clients" on public.clients
  for all using (auth.uid() = user_id) with check (auth.uid() = user_id);

create policy "owner_catalog_items" on public.catalog_items
  for all using (auth.uid() = user_id) with check (auth.uid() = user_id);

create policy "owner_quotes" on public.quotes
  for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
```

### 2. Criar o bucket `logos` e suas políticas de Storage

No **SQL Editor**, execute também:

```sql
insert into storage.buckets (id, name, public)
values ('logos', 'logos', true)
on conflict (id) do update set public = true;

drop policy if exists "logos_public_read" on storage.objects;
drop policy if exists "logos_owner_insert" on storage.objects;
drop policy if exists "logos_owner_update" on storage.objects;
drop policy if exists "logos_owner_delete" on storage.objects;

create policy "logos_public_read" on storage.objects
  for select using (bucket_id = 'logos');

create policy "logos_owner_insert" on storage.objects
  for insert to authenticated
  with check (
    bucket_id = 'logos'
    and (storage.foldername(name))[1] = auth.uid()::text
  );

create policy "logos_owner_update" on storage.objects
  for update to authenticated
  using (
    bucket_id = 'logos'
    and (storage.foldername(name))[1] = auth.uid()::text
  )
  with check (
    bucket_id = 'logos'
    and (storage.foldername(name))[1] = auth.uid()::text
  );

create policy "logos_owner_delete" on storage.objects
  for delete to authenticated
  using (
    bucket_id = 'logos'
    and (storage.foldername(name))[1] = auth.uid()::text
  );
```

### 3. Informar URL e Anon Key

No painel do Supabase, vá em **Project Settings → API** (ou **API Keys**) e copie:
- **Project URL** (formato `https://SEU-REF.supabase.co`)
- **anon / publishable key**

Você pode configurá-las de duas formas:
1. **Arquivo local `supabase-config.js`** (já listado no `.gitignore`):
   Copie `supabase-config.example.js` para `supabase-config.js` e preencha:
   ```js
   window.ORCAPRO_SUPABASE_CONFIG = {
     url: 'https://SEU-REF.supabase.co',
     anonKey: 'SUA_ANON_OU_PUBLISHABLE_KEY'
   };
   ```
2. **Pela tela inicial**: ao abrir `index.html` sem preencher `supabase-config.js`, a tela de conexão solicita a URL e a Anon Key e as salva localmente no navegador (`orcapro_supabase_conn`).

---

## Como Executar

1. Abra a pasta no VS Code e execute `index.html` com a extensão **Live Server** (ou abra diretamente no navegador / publique em qualquer hospedagem estática como Vercel, Netlify ou GitHub Pages).
2. Crie uma conta ou faça login na tela inicial.
3. Acesse **Configurações** para preencher os dados da empresa, escolher a cor da marca e enviar a logomarca.

---

## Segurança

- Utilize **apenas** a chave pública **`anon` / `publishable`** no frontend. **Nunca** coloque a chave `service_role` / `secret` no `index.html` ou no repositório.
- O isolamento de dados entre usuários é garantido no servidor pelo **RLS** (`auth.uid() = user_id`) e pelas políticas de Storage (`<user_id>/...`).
- Se o sistema for de uso privado, desative o cadastro aberto em **Authentication → Sign In / Providers → Allow new users to sign up**.
- O bucket `logos` é público para leitura (necessário para exibir a logo nos PDFs); não armazene arquivos confidenciais nele.

---

## Observações

- A opção **"Incluir espaço para assinatura no documento"** não possui coluna dedicada na tabela `public.quotes` atual, portanto retorna marcada (`true`) ao recarregar um orçamento salvo.
- A data de solicitação por item (`requestDate`) é armazenada dentro do JSONB `public.quotes.items`, sem exigir alteração de schema.
