# Présentation du projet

Le projet consiste à développer une application web de réservation de salles, utilisable aussi bien pour des salles de classe que pour des salles de réunion. Elle doit permettre de consulter le planning d’une salle, de vérifier sa disponibilité et de la réserver lorsqu’un créneau est libre.

Un écran placé à l’entrée de chaque salle affichera son état actuel — **libre ou occupée** — ainsi que les réservations à venir. Les cours et autres activités planifiés à l’avance devront également apparaître dans ce planning, afin de donner une vue complète de l’occupation de la salle et d’éviter les réservations qui se chevauchent.

## Fonctionnement envisagé

1. L’utilisateur consulte la disponibilité d’une salle dans l’application.
2. Si le créneau souhaité est libre, il effectue une réservation.
3. Le planning est mis à jour dans l’application et sur l’écran situé devant la salle.
4. Pendant le créneau réservé, l’accès à la salle pourrait être autorisé au moyen d’une poignée NFC.

La partie NFC fait partie du projet, mais son fonctionnement précis reste à définir : identification de l’utilisateur, moyen utilisé pour ouvrir la porte et durée de validité de l’accès.

## Infrastructure

Le système sera hébergé sur un ordinateur faisant office d’hyperviseur. Plusieurs machines virtuelles Linux permettront de répartir les composants du projet et de séparer les services. L’architecture détaillée sera définie au cours du développement.