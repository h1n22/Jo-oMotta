# Configuração Firebase

## ✅ Projeto Criado
- **Projeto:** tecblog-ccb45
- **Database URL:** https://tecblog-ccb45-default-rtdb.firebaseio.com

## 🔒 Configurar Regras de Segurança

1. Vá ao Firebase Console
2. Clique em "Realtime Database"
3. Vá para a aba "Regras"
4. Substitua o conteúdo pelas regras abaixo:

```json
{
  "rules": {
    "marcas": {
      ".read": true,
      ".write": false
    }
  }
}
```

⚠️ **Importante:** Isso permite LEITURA para todos, mas ESCRITA APENAS pelo painel admin.

Se quiser proteção total, use autenticação (adicionar depois).

## 🚀 Como Usar

1. O site agora sincroniza com Firebase
2. Quando alguém adiciona/edita/deleta um celular, todos veem a mudança
3. Dados salvos automaticamente em tempo real

## 📱 Testar

1. Abra o site em duas abas diferentes
2. Adicione um celular em uma aba
3. Veja aparecer automaticamente na outra aba ✨

## ⚡ Próximas Melhorias (Opcional)

- Adicionar autenticação com email/senha no admin
- Backups automáticos
- Analytics de visitas
