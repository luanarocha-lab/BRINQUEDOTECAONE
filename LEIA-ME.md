# Brinquedoteca ONE · Sistema de agendamento

Página para os pais agendarem + área da recepção. Roda 100% grátis no Netlify
(Netlify Functions + Netlify Blobs para guardar os agendamentos).

## Páginas
- `/`            → página de agendamento (link para divulgar / QR code / IONE no WhatsApp)
- `/admin.html`  → painel da recepção (lista do dia, WhatsApp do responsável, cancelar, imprimir)

## Como publicar (uma vez)
1. Crie um repositório no GitHub e suba esta pasta inteira.
2. No Netlify: **Add new site → Import an existing project → GitHub** → escolha o repositório.
   As configurações já vêm do `netlify.toml` (não precisa mudar nada). Clique em **Deploy**.
3. Em **Site configuration → Environment variables**, crie:
   - `ADMIN_SENHA` = a senha da recepção
   Depois vá em **Deploys → Trigger deploy** para aplicar.
4. (Opcional) Em **Domain management**, troque o nome do site, ex.: `brinquedoteca-one.netlify.app`.

> Importante: o "arrastar e soltar a pasta" do Netlify NÃO funciona aqui, porque as
> funções precisam instalar a dependência `@netlify/blobs`. Use GitHub (passo 2)
> ou a Netlify CLI (`npm i -g netlify-cli` → `netlify deploy --build --prod`).

## Como ajustar horários, vagas e feriados
Tudo fica em `netlify/lib/config.mjs`:
- `vagasPorHorario` — quantas crianças por horário (padrão 8)
- `duracaoMinutos` — tamanho de cada horário (padrão 60)
- `funcionamento` — faixas de horário por dia da semana (0 = domingo)
- `datasFechadas` — feriados/eventos sem brinquedoteca
- `diasAFrente` — até quantos dias à frente dá para agendar
- `maxPorTelefoneDia` — limite de agendamentos por telefone no dia
Salvou e subiu no GitHub → o Netlify publica sozinho.

## Regras já incluídas
- Não deixa agendar horário lotado nem horário que já passou (fuso de Brasília)
- Limite por telefone por dia e bloqueio de agendamento duplicado
- Recepção cancela pelo painel e a vaga volta na hora
