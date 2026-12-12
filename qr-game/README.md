# QR Friends — registro público v1

O arquivo registry.json é um registro público inicialmente vazio. Não é uma API de autenticação. Não publicar login privado, senha, hash de senha, e-mail, saldo, dados fiscais, credenciais ou tokens. IDs são strings de 4 a 8 dígitos, preservando zeros à esquerda. O alias público é opcional e não deve ser usado como login. Não cadastrar usuários reais até definir privacidade, consentimento, retenção e serviço seguro de escrita.

## Escrita
Somente serviço intermediário autorizado, com credencial restrita mantida no servidor. Validar titularidade mediante desafio e assinatura de chave por instalação, unicidade de ID, ausência de autoindicação, uma indicação por novo cadastro, idempotência e concorrência. Validar schema e invariantes de negócio. O SHA do arquivo deve ser usado como precondição de atualização e conflitos devem ser tratados por releitura e revalidação. A leitura pública não comprova titularidade. Não embutir PAT no APK.

## Estado
Serviço intermediário ainda não configurado. Não há integração ativa com Android. Valores de recompensas ficam no aplicativo. O registro público não deve ser considerado fonte de autoridade de autenticação; preferir disponibilização mínima e consulta autenticada para eventos individuais antes de produção.
