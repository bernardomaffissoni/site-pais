# Site de Carlos Fernandes (pai do Bernardo)

Página única em HTML e CSS. Só `public/` vai ao ar. `material/` tem áudio e fotos originais e fica fora do git.
Fale com o Bernardo em português, direto. Para ver o site, use o servidor `site` do `.claude/launch.json`.

## Decidido
- Foco: holding familiar e planejamento sucessório. Outras áreas em uma linha só.
- Visual: branco e vinho da logo, colinas com araucárias irregulares, Source Serif 4 + Source Sans 3. Aprovado na direção; não recomeçar.
- A voz vem do áudio dele (`material/audio-carlos.txt`). Cada irregularidade tem motivo: pergunta gigante, resposta deslocada, árvores tortas. Nada de erro aleatório, grade de cartões, ícones genéricos ou degradê decorativo.
- Recomendado: este site substituir o atual e receber o link do Instagram. O Carlos ainda não confirmou.

## Regras
- Provimento 205/2021 da OAB: informativo e sóbrio. Sem promessa de resultado, casos concretos, preço, gratuidade, superioridade, economia de imposto ou "proteção garantida".
- Não inventar fatos, falas, números ou fotos. Se faltar, perguntar.
- Não publicar nem mexer em domínio ou DNS sem o ok do Bernardo.

## Dados
- Carlos Fernandes, OAB/PR 21.381. Unisinos, formado em dez/1993. Escritório aberto em 01/01/1994.
- Av. Júlio Assis Cavalheiro, 138, Francisco Beltrão, PR, 85601-000. Fixo (46) 3524-2942.
- WhatsApp provável: (46) 99918-5377, a confirmar. Vai em `WHATSAPP`, no fim de `public/index.html`, como `5546999185377`. Com o campo vazio, os botões ligam para o fixo.
- E-mail carlos@advfernandes.com: veio do site antigo, a confirmar.

## Sites atuais
- advogadocarlosfernandes.com.br (parece Builderall; link da bio do Instagram): os dois botões de WhatsApp usam `wa.me/4630552942`, número errado. Corrigir lá primeiro.
- advfernandes.com (antigo, sem HTTPS, usa Flash): DNS na KingHost, e-mail no Google. Ao trocar DNS, copiar antes todos os registros e preservar os MX.

## Falta
- [ ] Carlos aprovar textos e falas (as frases foram ajustadas de leve) e o uso de "todo problema tem solução"
- [ ] Confirmar WhatsApp, e-mail, outras áreas e atendimento em todo o Brasil
- [ ] Foto da placa da recepção (na seção vinho, junto da frase da placa) e foto dele trabalhando
- [ ] Logo em tamanho maior (a atual tem 177 px)
- [x] GitHub: repositório privado `site-pais`
- [x] Cloudflare (Worker estático `site-pais`, não Pages): cada push na `main` publica só `public`, conforme `wrangler.jsonc`. Link de teste: https://site-pais.bernardo-db1.workers.dev
- [ ] Aprovação por escrito, e só depois o domínio
- [ ] Anotar quantas pessoas chamam por mês, antes e depois
