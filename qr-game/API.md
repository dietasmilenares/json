# QR Game API — contrato v1.2.0

Fonte: relatório de publicação do agente Cloudflare de 2026-12-12 e autoteste v1.1.1 persistido no GitHub. O código-fonte do Worker não foi auditado diretamente nesta atualização. Healthcheck de produção informado pelo agente; confirmação externa independente não disponível.

Base: https://qr-game-api.dietasmilenares.workers.dev

## Autenticação

ECDSA P-256 / SHA-256. Uma chave por conta local, com privada não exportável no Android Keystore. Chave pública em ponto SEC1 não comprimido 0x04 || X(32) || Y(32), total 65 bytes, base64url sem padding (87 caracteres). Não usar SubjectPublicKeyInfo/X.509 como substituto. Em Java, ECPublicKey.getW() devolve ECPoint; construir o ponto com coordenadas unsigned de 32 bytes cada. Assinatura P1363 r||s (64 bytes) ou DER conforme contrato informado. DER tem comprimento variável; para evitar ambiguidades de tamanho, preferir converter estritamente DER para P1363 no cliente e validar em testes de vetores.

String canônica UTF-8, seis linhas separadas por LF, sem LF final (confirmar vetor interoperável):

    QRGAME-V1
    <METHOD>
    <PATH>
    <X-QR-Timestamp>
    <X-QR-Nonce>
    <sha256_hex(corpo_bruto)>

Hash SHA-256 hexadecimal do corpo exato que será transmitido. Não reserializar depois de assinar. Método maiúsculo, caminho literal sem host. X-QR-Timestamp em segundos Unix, tolerância ±300s; X-QR-Nonce único, 16–64 caracteres base64url; X-QR-Signature assinatura base64url; X-QR-Id nas rotas autenticadas; Content-Type application/json nos POST. Idempotency-Key opcional 8–128 caracteres [A-Za-z0-9._:-]. Repetir uma operação incerta com mesmo corpo e mesma chave de idempotência, mas nonce/timestamp/assinatura novos. Em registro, prova de posse pela nova chave. Nas demais rotas autenticadas, usar chave da conta registrada. Não reutilizar a mesma chave para IDs distintas.

## Rotas

| Método e caminho | Auth | Limite informado por IP/min |
|---|---|---:|
| GET / | nenhuma | 300 |
| GET /v1/health | nenhuma | 300 |
| POST /v1/users/check | nenhuma | 60 |
| POST /v1/users/register | chave nova | 10 |
| POST /v1/referrals/validate | nenhuma | 60 |
| POST /v1/referrals/sync | registrada | 120 |
| POST /v1/auth/verify | registrada | 120 |
| POST /v1/auth/rotate-key | registrada | 10 |

- check: {"id":"0042"} → data.id, valid_format, available, registered, reason, server_time. Disponibilidade não é reserva.
- register: {"id":"0007","public_key":"<base64url>","referred_by":"0042"}; referred_by opcional. HTTP 201 → data.user, data.referral (quando houver), commit, server_time. Referrer e novo jogador devem ser distintos; criação da relação no mesmo commit.
- validate: {"id":"5555","referred_by":"0042"} → data.valid, reason, referrer_exists, referrer. Consulta não altera o registro.
- sync: {"since":"<ISO-8601>","limit":100} → data.id, events, count, total_matching, cursor, has_more, server_time. Cada evento: event_id, type=referral.created, role=referrer ou referee, referrer_id, referee_id, created_at. Usar cursor conforme servidor; testar empates de timestamp e paginação antes de confiar em cursor incremental; a deduplicação persistente por event_id e conta é indispensável.
- verify: resposta data.authenticated, id, created_at, referred_by, auth, server_time. Corpo exato e casos de recuperação de relógio devem ser confirmados com integração; check não autenticado também fornece server_time.
- rotate-key: {"new_public_key":"<base64url>"} → data.rotated. Assinar com chave atual; preservar a antiga até confirmação com nova. Sem recuperação de chave perdida.

Sucesso: {"ok":true,"data":{},"request_id":"uuid"}.
Erro: {"ok":false,"error":{"code":"...","message":"..."},"request_id":"uuid"}.

Códigos informados: INVALID_ID_FORMAT, INVALID_ID_TYPE, INVALID_PUBLIC_KEY, INVALID_JSON, INVALID_BODY, INVALID_NONCE, INVALID_TIMESTAMP, INVALID_IDEMPOTENCY_KEY, UNSUPPORTED_MEDIA_TYPE, PAYLOAD_TOO_LARGE, AUTH_HEADERS_MISSING, AUTH_ID_MISSING, TIMESTAMP_OUT_OF_WINDOW, INVALID_SIGNATURE, REPLAY_DETECTED, USER_NOT_FOUND, LEGACY_USER_NO_KEY, ID_ALREADY_REGISTERED, REFERRER_NOT_FOUND, SELF_REFERRAL, REFERRAL_ALREADY_EXISTS, IDEMPOTENCY_KEY_REUSED, REGISTRY_BUSY, REGISTRY_CONFLICT, RATE_LIMITED, STATE_UNAVAILABLE, GITHUB_READ_FAILED, GITHUB_WRITE_FAILED, NOT_FOUND, METHOD_NOT_ALLOWED.

## Integração e critérios

O Worker v1.2.0 foi reportado em produção; 30 testes aprovados pertencem à v1.1.1 em ambiente isolado. Não criar registros fictícios no definitivo. Testar cliente com mocks, Android API 24+ e em ambiente isolado autorizado; duas instalações para homologação final. Validar paginação, limites, timeout pós-commit, concorrência, rejeição de assinatura inválida, alteração de cabeçalhos, backup/reinstalação e idempotência por conta. O protocolo documentado não inclui X-QR-Id nem Idempotency-Key na string canônica; revisar seu vínculo com a identidade e o corpo no servidor antes de produção pública. Não alegar que os 30 testes cobrem essas lacunas. Não publicar app até revisão de privacidade e fraude de múltiplos cadastros; chave por conta não identifica uma pessoa única.

A API cria indicação no cadastro, não contém endpoint de qualificação fiscal ou inclusão tardia de indicador. O Android atual possui ambas as regras legadas; não inventar endpoints nem confundir referral.created com qualificação fiscal. Implementar conforme regra de produto acordada, com crédito e deduplicação na mesma transação Room; não duplicar caminhos local/remoto.

Não enviar login, senha, dados fiscais ou saldo. Não há dinheiro real no jogo.
