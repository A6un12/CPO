-- CPO Quiz: shared coupons + Google user records (run once in Supabase SQL Editor)

create table public.coupons (
  code text primary key,
  created_at timestamptz not null default now()
);

create table public.admins (
  email text primary key
);

create table public.app_users (
  id uuid primary key references auth.users(id) on delete cascade,
  email text,
  full_name text,
  avatar_url text,
  provider text,
  first_login timestamptz not null default now(),
  last_login timestamptz not null default now(),
  login_count integer not null default 1
);

alter table public.coupons enable row level security;
alter table public.admins enable row level security;
alter table public.app_users enable row level security;

-- admin = a Google-verified account whose email is listed in public.admins
create or replace function public.is_admin()
returns boolean language sql stable security definer set search_path = public as $$
  select exists (
    select 1 from public.admins a
    where lower(a.email) = lower(coalesce(auth.jwt() ->> 'email', ''))
      and coalesce((auth.jwt() -> 'user_metadata' ->> 'email_verified')::boolean, false)
  )
$$;
revoke all on function public.is_admin() from public, anon;
grant execute on function public.is_admin() to authenticated;

create policy "admin reads coupons" on public.coupons for select to authenticated using (public.is_admin());
create policy "admin adds coupons" on public.coupons for insert to authenticated with check (public.is_admin());
create policy "admin deletes coupons" on public.coupons for delete to authenticated using (public.is_admin());
create policy "read own user row" on public.app_users for select to authenticated using (id = auth.uid() or public.is_admin());

create or replace function public.check_coupon(c text)
returns boolean language sql security definer set search_path = public as $$
  select exists (select 1 from public.coupons where code = upper(regexp_replace(c, '\s+', '', 'g')))
$$;
revoke all on function public.check_coupon(text) from public;
grant execute on function public.check_coupon(text) to anon, authenticated;

create or replace function public.register_login()
returns void language plpgsql security definer set search_path = public as $$
declare u uuid := auth.uid(); j jsonb := auth.jwt();
begin
  if u is null then return; end if;
  insert into public.app_users (id, email, full_name, avatar_url, provider)
  values (u, j ->> 'email',
          coalesce(j -> 'user_metadata' ->> 'full_name', j -> 'user_metadata' ->> 'name'),
          coalesce(j -> 'user_metadata' ->> 'avatar_url', j -> 'user_metadata' ->> 'picture'),
          j -> 'app_metadata' ->> 'provider')
  on conflict (id) do update set
    email = excluded.email, full_name = excluded.full_name, avatar_url = excluded.avatar_url,
    last_login = now(), login_count = public.app_users.login_count + 1;
end $$;
revoke all on function public.register_login() from public, anon;
grant execute on function public.register_login() to authenticated;

insert into public.coupons (code) values ('CPO661') on conflict do nothing;

-- then add YOUR Google email as admin (replace the address):
insert into public.admins (email) values ('arun1731265@gmail.com') on conflict do nothing;
