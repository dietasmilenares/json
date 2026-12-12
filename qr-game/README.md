# QR Friends — registro público v2

Atualização documental: 2026-12-12. Projeto Android: QR-GAME-ANDROID-2.

## Arquitetura e estado

- API: https://qr-game-api.dietasmilenares.workers.dev (v1.2.0, publicação e healthcheck informados pelo agente Cloudflare).
- Worker + Durable Object + GitHub. A escrita é exclusiva do Worker; nunca incluir PAT no APK.
- [Contrato da API](API.md), [schema v2](schema.json), [schema histórico v1](schema-v1.json), [configuração](config.json).
- [Relatório de autoteste](selftest-report.json): v1.1.1, 30/30 aprovados, execução 11bfe608-c707-4ebc-86c1-55f23af5e7eb. Não é teste de ponta a ponta no Android nem repetição na v1.2.0.
- [Registro definitivo](registry.json): na inspeção desta atualização ainda contém o objeto v1 vazio. O agente informa normalização v2 em memória e persistência na primeira escrita. Não foi alterado manualmente; a primeira escrita deverá confirmar a transição.
- [Registro de teste](registry.test.json) e write-test.json são evidências isoladas, não fontes de dados do aplicativo.
- Integração Android e homologação entre dispositivos pendentes. Remoção do segredo temporário informada pelo proprietário, sem verificação independente.

## Invariantes

IDs são strings de 4 a 8 dígitos. Preservar zeros à esquerda, unicidade global, uma indicação inicial por jogador e proibir autoindicação. Evento e cadastro devem ser gravados juntos. Assinaturas ECDSA e CAS do GitHub com revalidação de conflitos. Consultar eventos apenas pela API autenticada; não utilizar o JSON bruto como prova de titularidade ou autorização. A leitura pública não comprova posse da chave privada.

A versão 2 utiliza version numérico, public_key, created_at, referred_by e referee_id (não referred_id); não publica public_alias ou status da versão 1. schema.json descreve o formato persistido v2; schema-v1.json é apenas histórico.

## Privacidade e limites

O repositório é público: IDs pseudônimas, chaves públicas, horários e relações de indicação são potencialmente dados pessoais e podem ser correlacionados; o histórico Git pode preservá-los mesmo após exclusão. Não publicar logins, nomes, e-mails, senhas, hashes de senha, dados fiscais, saldos, progresso, tokens ou chaves privadas. Revisar minimização, transparência, base legal, retenção, exclusão e viabilidade de armazenamento privado antes da distribuição pública. Não considerar o teste de ausência de campos sensíveis como avaliação completa de privacidade.

A economia permanece local, sem dinheiro real. U$-D é moeda virtual; apenas AdMob monetiza para o proprietário. O Worker registra a relação de indicação, mas não comprova primeira NFC-e, não calcula recompensas e não autoriza alterações arbitrárias no saldo. A regra de qualificação do Android existente diverge do evento de cadastro; harmonizar conforme as decisões de produto do proprietário, evitando créditos duplicados.

O PAT possui expiração; acompanhar renovação sem incorporar credenciais no APK. Limites de API, crescimento do JSON, concorrência, recuperação de chave e abuso de contas precisam ser avaliados antes da distribuição em escala.
