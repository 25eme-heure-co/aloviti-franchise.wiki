# Réflexion technique

- Projet à très faible trafic car utilisé uniquement en interne (donc franchiseur/franchisé).
On va donc taper sur un droplet très faible (genre 500Mo de mémoire et 1 cpu, 20gb d'espace disque).

- Site statique avec du js et api en back (slim php)
- Pas de cache, ca serait overkill.
- Un serveur de bdd serait overkill => sqlite
- Serveur lighttpd + php-fpm avec un seul process.
- Opcache pour la perf
- Cache coté client et mécanisme de Etag pour détecter maj.
- Assets versionnés pour éviter un cache lag.