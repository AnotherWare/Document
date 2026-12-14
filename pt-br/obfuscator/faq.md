---
title: "Perguntas frequentes"
description: "Respostas curtas para as dúvidas mais comuns."
order: 70
---

**Vocês executam o meu código?**
Não. O ofuscador só lê e transforma o texto. Ele nunca roda o seu script.

**Vocês guardam o meu código?**
O código original não é guardado: guardamos só o resumo SHA-256 e o tamanho. O resultado fica disponível por 24 horas e depois é apagado.

**O script ofuscado funciona igual ao original?**
Sim. Ele faz a mesma coisa e mostra os erros nas mesmas linhas. Ele fica maior e, em laços muito pesados, mais lento.

**Posso formatar ou editar o script ofuscado?**
Não. Ele confere a si mesmo e se recusa a rodar se for alterado, inclusive por formatadores automáticos. Para mudar algo, edite o original e ofusque de novo.

**Reenviar o mesmo código cobra de novo?**
Sim. Cada `POST /obf/v1/jobs` é uma ofuscação nova e é cobrada. Se você só perdeu a resposta, recupere o resultado com `GET /obf/v1/jobs/ID/result`. Veja [Erros e repetição](/obfuscator/getting-started/errors-and-retries).

**A cota acumula para o mês seguinte?**
Não. A cota zera todo mês. O crédito avulso não vence.

**Por que o `maximum` gasta 2 da cota?**
Ele monta quatro interpretadores diferentes no mesmo script e dá mais trabalho para produzir.

**Fui cobrado por uma ofuscação que falhou. E agora?**
Toda falha devolve a cobrança: na hora, ou em até 3 minutos se o job travar. Confira o `ledger` em `GET /obf/v1/usage`; a devolução aparece como `refund`. Se não aparecer, fale com o suporte e informe o `job_id`.

**Posso chamar a API direto do navegador?**
Não é recomendado: a chave ficaria exposta. Chame do seu servidor.

**Quantas chaves posso ter?**
Até 20 ativas por conta (valor atual, em teste). Chaves revogadas não contam.

**Tem webhook ou fila?**
Não. A chamada ofusca na hora e devolve o resultado na mesma resposta.

Veja [Cobrança](/obfuscator/getting-started/billing), [Erros e repetição](/obfuscator/getting-started/errors-and-retries) e o [Glossário](/obfuscator/glossary).
