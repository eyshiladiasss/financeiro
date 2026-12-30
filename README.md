# Meu financeiro

## 1. Banco de dados (Supabase, plano gratuito)
1. Crie uma conta em https://supabase.com e um **New project** (região São Paulo).
2. Abra **SQL Editor**, cole o conteúdo de `supabase.sql` e clique em **Run**.
3. Em **Authentication > Users**, use **Add user > Create new user** com seu e-mail e uma senha forte (marque a confirmação automática).
4. Nas configurações de Authentication, **desative o cadastro de novos usuários** (Allow new users to sign up).
5. Em **Project Settings > API Keys**, copie a chave **publishable** (ou anon). A URL do projeto aparece no botão **Connect**.
6. No `index.html`, preencha `SUPABASE_URL` e `SUPABASE_KEY`.

Nunca coloque a chave **secret/service_role** nem sua senha no GitHub.

## 2. Publicar no GitHub Pages
1. Crie um repositório e envie `index.html` e `README.md`.
2. **Settings > Pages > Deploy from a branch > main / (root) > Save**.
3. O endereço do site aparece nessa mesma tela em alguns minutos.

No plano gratuito do GitHub, o repositório precisa ser público. Seus lançamentos não ficam nele: ficam no Supabase, protegidos por login.

## 3. Como usar
- Comece lançando o saldo atual de cada banco como **Entrada > Saldo inicial**.
- Dinheiro que vai de um banco seu para outro é **Transferência**, para não contar como ganho ou gasto.
- Compra no crédito: lance na data da compra. O saldo do banco já desconta na hora, então não lance o pagamento da fatura de novo.
- Relatório: botão **Gerar relatório em PDF** (no Painel saem os gráficos; no Extrato, a lista).

## Cuidados
- Projetos gratuitos do Supabase podem ser pausados após dias sem uso; é só reativar no painel deles.
- Exporte o extrato completo para Excel uma vez por mês, como cópia de segurança.
