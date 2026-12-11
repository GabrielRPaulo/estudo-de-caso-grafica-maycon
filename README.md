# E-commerce da Gráfica Maycon · estudo de caso

Loja virtual, painel administrativo e API de uma gráfica de comunicação visual em São Luís (MA), desenvolvidos por mim como freelancer entre junho e outubro de 2026.

**Site:** [www.mayconltda.com.br](https://www.mayconltda.com.br)
**Código:** privado, pertence ao cliente. Este repositório descreve o problema, as decisões técnicas e os resultados.

---

## O problema

Vender impressão sob medida pela internet é diferente de vender um produto de prateleira:

- o preço de banners, lonas e adesivos depende de **largura × altura × quantidade** e dos acabamentos escolhidos;
- o mesmo produto tem **preço de balcão (CPF)** e **preço de revenda (CNPJ)**;
- o cliente precisa enviar a **arte**, e esses arquivos chegam a vários gigabytes;
- a gráfica precisa **conferir a arte**, cobrar, emitir nota fiscal e entregar.

## Stack

| Camada | Tecnologias |
| --- | --- |
| Front-end | React 19, Vite, Tailwind CSS, Zustand, React Router |
| Back-end | Node.js 22, Express 5, API REST em camadas (rotas, controllers, services) |
| Banco e autenticação | PostgreSQL (Supabase), migrações SQL versionadas |
| Arquivos e e-mail | AWS S3 (URLs pré-assinadas e envio em partes) e AWS SES |
| Integrações | Mercado Pago (Pix), Melhor Envio (frete), Focus NFe (NF-e) |
| Infraestrutura | Cloudflare Pages (site), API em Docker numa VPS, backup diário do banco com GitHub Actions |
| Qualidade | 108 testes automatizados com `node:test`, Lighthouse |

```mermaid
flowchart LR
    C[Cliente no navegador] -->|React + Vite| CF[Cloudflare Pages]
    C -->|REST + JWT| API[API Node.js / Express em Docker]
    C -->|arte em partes, URL pré-assinada| S3[(AWS S3)]
    API --> DB[(PostgreSQL / Supabase)]
    API --> S3
    API --> SES[AWS SES - e-mails]
    API --> MP[Mercado Pago - Pix]
    MP -->|webhook assinado| API
    API --> ME[Melhor Envio - frete]
    API --> NF[Focus NFe - NF-e]
```

## Decisões técnicas

**Preço calculado no navegador e validado no servidor.** A tela mostra o preço na hora, a partir das medidas e dos acabamentos, mas o pedido só segue se a API chegar ao mesmo valor: uma divergência acima de R$ 0,01 é recusada. O desconto de revenda depende do perfil (CPF ou CNPJ) guardado no servidor, nunca de um campo enviado pelo navegador.

**Arquivos grandes direto para o S3.** A arte não passa pela API: o navegador envia direto para o AWS S3 com URLs pré-assinadas. Acima de cerca de 32 MB o envio é feito em partes, a parte que falha é repetida e o envio espera a internet voltar, sem recomeçar do zero. O limite é de 5 GB, e o cliente vê o andamento e pode cancelar.

**Pagamento confirmado pelo servidor.** O pedido muda para "pago" só quando chega o webhook do Mercado Pago, com a assinatura conferida. O estorno é feito pelo painel e segue uma regra de consistência com a nota fiscal já emitida.

**Nota fiscal com cuidado.** A emissão e o cancelamento de NF-e (DANFE e XML) usam a Focus NFe. A emissão automática fica desligada até o contador validar os parâmetros fiscais.

**Acesso por papéis.** Cliente, revendedor, administrador e admin master, com middleware de RBAC nas rotas e testes que tentam usar cada rota com o papel errado.

**Segurança e LGPD.** Limite de requisições por IP na autenticação e no envio de arquivos, proteção contra robôs (Cloudflare Turnstile) no cadastro e na recuperação de senha, aceite de termos registrado e exclusão de conta pelo próprio cliente.

**Custo zero de hospedagem.** Site no Cloudflare Pages, banco no plano gratuito do Supabase e API em Docker (Node 22, usuário sem root e healthcheck) numa VPS cedida.

## Fluxo do pedido

1. O cliente escolhe o produto, informa as medidas e envia a arte.
2. O frete é cotado no Melhor Envio pelo CEP e pelo peso; em São Luís, há entrega local.
3. O pagamento é por Pix, com QR Code e copia e cola.
4. O webhook confirma o pagamento e o cliente recebe um e-mail (AWS SES).
5. A gráfica confere a arte. Se recusar, o cliente recebe o motivo e reenvia o arquivo.
6. A gráfica produz, emite a NF-e e envia, com código de rastreio.

## Testes

São 108 testes automatizados (`node:test`) sobre as regras que mais custariam caro se quebrassem: cálculo de preços, autenticação, permissões por papel, dono do produto, aceite de termos, exclusão de conta, comissão no checkout e webhook de pagamento.

Eles encontraram **dois defeitos antes da operação**, um de regra de negócio e um de permissão, que foram corrigidos.

## Resultados

| Métrica | Antes | Depois |
| --- | --- | --- |
| Pacote JavaScript | 616 kB | 274 kB |
| Lighthouse, celular | 64 | 84 |
| Lighthouse, computador | 72 | 93 |
| Acessibilidade (Lighthouse) | | 100 |

O projeto foi entregue em outubro de 2026, com um guia de uso e operação de 41 páginas para a equipe da gráfica. A loja abre ao público no Natal de 2026.

---

**Gabriel Paulo** · Desenvolvedor Full Stack · [LinkedIn](https://www.linkedin.com/in/gabriel-paulo-947376281/) · gabrielpaulodev@gmail.com
