### Ce que ce paquet installe

Une tuile sur le tableau de bord qui redirige vers [Resend](https://resend.com) —
le service d'API e-mail pour développeurs. Aucun service local n'est exécuté :
nginx répond par une redirection 302 vers `https://resend.com/`, et le portail
affiche une tuile avec le logo Resend.

### Fonctionnalités

- Tuile du portail avec le logo Resend, lien rapide vers resend.com
- Redirection nginx pure — aucun processus d'application, pas de base de données
