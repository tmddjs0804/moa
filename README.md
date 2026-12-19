-- MOA 기본 데이터베이스 설정
-- Supabase 대시보드 > SQL Editor > New query 에 붙여넣고 Run 하세요.

create table if not exists public.creators (
  user_id uuid primary key references auth.users(id) on delete cascade,
  display_name text not null,
  bio text not null default '',
  created_at timestamptz not null default now()
);

create table if not exists public.help_services (
  id uuid primary key default gen_random_uuid(),
  creator_id uuid not null references public.creators(user_id) on delete cascade,
  title text not null,
  description text not null,
  created_at timestamptz not null default now()
);

create table if not exists public.posts (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  content text not null,
  created_at timestamptz not null default now()
);

alter table public.creators enable row level security;
alter table public.help_services enable row level security;
alter table public.posts enable row level security;

drop policy if exists "Creators are viewable by everyone" on public.creators;
create policy "Creators are viewable by everyone" on public.creators for select using (true);
drop policy if exists "Users can create own creator profile" on public.creators;
create policy "Users can create own creator profile" on public.creators for insert to authenticated with check (auth.uid() = user_id);
drop policy if exists "Users can update own creator profile" on public.creators;
create policy "Users can update own creator profile" on public.creators for update to authenticated using (auth.uid() = user_id) with check (auth.uid() = user_id);

drop policy if exists "Help services are viewable by everyone" on public.help_services;
create policy "Help services are viewable by everyone" on public.help_services for select using (true);
drop policy if exists "Creators can add own help services" on public.help_services;
create policy "Creators can add own help services" on public.help_services for insert to authenticated with check (auth.uid() = creator_id and exists (select 1 from public.creators c where c.user_id = auth.uid()));
drop policy if exists "Creators can delete own help services" on public.help_services;
create policy "Creators can delete own help services" on public.help_services for delete to authenticated using (auth.uid() = creator_id);

drop policy if exists "Posts are viewable by everyone" on public.posts;
create policy "Posts are viewable by everyone" on public.posts for select using (true);
drop policy if exists "Users can create own posts" on public.posts;
create policy "Users can create own posts" on public.posts for insert to authenticated with check (auth.uid() = user_id);
drop policy if exists "Users can delete own posts" on public.posts;
create policy "Users can delete own posts" on public.posts for delete to authenticated using (auth.uid() = user_id);

grant select, insert, update on public.creators to anon, authenticated;
grant select, insert, delete on public.help_services to anon, authenticated;
grant select, insert, delete on public.posts to anon, authenticated;
