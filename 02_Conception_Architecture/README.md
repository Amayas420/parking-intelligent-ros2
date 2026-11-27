DOSSIER DE CONCEPTION ET D’ARCHITECTURE
Contrôle d’accès intelligent à un parking — ROS 2 Jazzy / Gazebo Harmonic
Projet universitaire — Deuxième étape : Conception et architecture

Établissement : à compléter
Équipe : à compléter
Année universitaire : à compléter  
1. Objet du document
Ce document présente la conception technique du système de contrôle d’accès intelligent à un parking. Il complète le cahier des charges : celui-ci définit les besoins et les résultats attendus, tandis que ce dossier décrit l’organisation logicielle proposée, les échanges entre les composants et leur interaction avec la simulation.

La conception ci-dessous est prévisionnelle. Les choix qui dépendent encore de l’implémentation Gazebo (type exact de capteur, interface de commande de l’articulation et topics Gazebo) devront être confirmés pendant la réalisation.
2. Vue d’ensemble de l’architecture
Le système est organisé autour de trois nœuds ROS 2 :
- sensor_node : récupère l’état des détections simulées.
- controller_node : applique les règles de fonctionnement et gère la machine à états.
- barrier_node : traduit les commandes logiques en commandes de mouvement pour la barrière simulée.
Gazebo représente l’environnement simulé : parking, véhicule, capteurs et barrière articulée. ros_gz_bridge assure les échanges entre ROS 2 et Gazebo lorsque les interfaces utilisées nécessitent un pont.
```mermaid
flowchart TB
    subgraph SIM["Simulation Gazebo Harmonic"]
        CAR["Véhicule simulé"]
        ENTRY["Détection à l'entrée"]
        ZONE["Détection de la zone de passage"]
        GATE["Barrière articulée"]
        CAR --> ENTRY
        CAR --> ZONE
    end
    subgraph ROS["Application ROS 2 Jazzy"]
        SENSOR["sensor_node"]
        CTRL["controller_node"]
        BARRIER["barrier_node"]
        AUTH["Autorisation simulée<br/>commande / script de test"]
    end
    ENTRY -->|"donnée de détection"| SENSOR
    ZONE -->|"présence / obstacle"| SENSOR
    SENSOR -->|"/parking/vehicle_detected<br/>/parking/zone_occupied"| CTRL
    AUTH -->|"/parking/access_granted"| CTRL
    CTRL -->|"/parking/barrier_command"| BARRIER
    BARRIER -->|"commande de l'articulation<br/>via l'interface Gazebo retenue"| GATE
    CTRL -->|"/parking/barrier_state"| OBS["Suivi dans le terminal"]
```
Le contrôleur combine les informations de présence avec l’autorisation d’accès. Il publie ensuite une commande OPEN ou CLOSE. Le nœud de commande transmet l’ordre à l’articulation dans Gazebo.
3. Décomposition fonctionnelle des nœuds
3.1 sensor_node — Acquisition des détections
Rôle : récupérer les informations issues des capteurs simulés et les rendre disponibles dans ROS 2.

Entrées prévues :
- état du détecteur de véhicule à l’entrée ;
- état du détecteur de présence dans la zone de passage.
Sorties ROS 2 :
- /parking/vehicle_detected (std_msgs/Bool) ;
- /parking/zone_occupied (std_msgs/Bool).
Traitement :
1. Lire les valeurs fournies par les capteurs simulés.
2. Convertir chaque détection en valeur booléenne (true ou false).
3. Publier les états sur les topics correspondants.
Le choix précis des capteurs Gazebo et de leur interface ROS-Gazebo sera fixé pendant la modélisation et l’intégration.
3.2 controller_node — Décision et logique de contrôle
Rôle : appliquer les règles du cahier des charges et piloter la machine à états de la barrière.

Entrées ROS 2 :
- /parking/vehicle_detected (std_msgs/Bool) ;
- /parking/zone_occupied (std_msgs/Bool) ;
- /parking/access_granted (std_msgs/Bool).
Sorties ROS 2 :
- /parking/barrier_command (std_msgs/String) ;
- /parking/barrier_state (std_msgs/String).
Traitement prévu :
1. Attendre la détection d’un véhicule.
2. Attendre une décision d’autorisation.
3. En cas de refus, maintenir la barrière fermée.
4. En cas d’autorisation, demander l’ouverture.
5. Maintenir la barrière ouverte tant que la zone est occupée.
6. Lorsque la zone reste libre pendant 2 secondes, demander la fermeture.
7. Si la zone devient occupée pendant la fermeture, demander la réouverture.
8. Faire expirer la demande si aucune autorisation n’est reçue après 10 secondes.
Les délais de 2 secondes et 10 secondes sont prévus comme paramètres modifiables.

Source de l’autorisation : le cahier des charges prévoit une autorisation simulée par une commande logicielle. Dans la première version, cette valeur peut être publiée par une commande ROS 2 ou un script de test sur /parking/access_granted. Cela ne nécessite pas d’ajouter un quatrième nœud applicatif.
3.3 barrier_node — Commande de l’actionneur simulé
Rôle : recevoir la commande logique et agir sur l’articulation de la barrière dans Gazebo.

Entrée ROS 2 :
- /parking/barrier_command (std_msgs/String) avec les valeurs OPEN ou CLOSE.
Traitement prévu :
1. Recevoir OPEN ou CLOSE.
2. Convertir l’ordre en consigne de mouvement.
3. Transmettre cette consigne à l’articulation de la barrière dans Gazebo.
4. La position cible est de 90° en ouverture et de 0° en fermeture.
L’interface exacte de commande de l’articulation (plugin Gazebo, contrôleur ou autre mécanisme compatible) reste à choisir et à valider lors de l’intégration. Le retour réel de position pourra être ajouté si l’interface Gazebo choisie le permet.
4. Interfaces de communication ROS 2
Les topics applicatifs définis dans le cahier des charges sont récapitulés ci-dessous.
Topic	Type de message	Émetteur prévu	Récepteur prévu	Signification
/parking/vehicle_detected	std_msgs/Bool	sensor_node	controller_node	true si un véhicule est détecté à l’entrée.
/parking/zone_occupied	std_msgs/Bool	sensor_node	controller_node	true si la zone est occupée par un véhicule ou un obstacle.
/parking/access_granted	std_msgs/Bool	commande logicielle ou script de test	controller_node	true si l’accès est autorisé, false sinon.
/parking/barrier_command	std_msgs/String	controller_node	barrier_node	Ordre logique OPEN ou CLOSE.
/parking/barrier_state	std_msgs/String	controller_node	terminal / outils ROS 2	État logique de la barrière.


Les topics applicatifs sont distingués des éventuels topics internes de Gazebo. Les noms et types de ces derniers dépendront du capteur et du mécanisme de commande choisis lors de l’intégration.
5. Logique de fonctionnement
5.1 Diagramme d’activité
```mermaid
flowchart TD
    A([Début]) --> B["Barrière fermée"]
    B --> C{"Véhicule détecté ?"}
    C -- Non --> B
    C -- Oui --> D["Attendre l'autorisation"]
    D --> E{"Autorisation reçue dans les 10 s ?"}
    E -- Non --> F["Expiration de la demande"]
    F --> B
    E -- "Oui, refus" --> B
    E -- "Oui, accord" --> G["Commander l'ouverture"]
    G --> H["Barrière ouverte"]
    H --> I{"Zone occupée ?"}
    I -- Oui --> H
    I -- Non --> J["Vérifier le délai de 2 s"]
    J --> K{"Zone toujours libre après 2 s ?"}
    K -- Non --> H
    K -- Oui --> L["Commander la fermeture"]
    L --> M{"Obstacle détecté pendant la fermeture ?"}
    M -- Oui --> G
    M -- Non --> N{"Barrière à 0° ?"}
    N -- Non --> M
    N -- Oui --> B
```
5.2 Machine à états
État actuel	État suivant	Condition de transition
FERMÉE	OUVERTURE	Un véhicule est détecté et l’accès est autorisé.
OUVERTURE	OUVERTE	La barrière atteint un angle de 90°.
OUVERTE	FERMETURE	La zone de passage reste libre pendant 2 secondes.
FERMETURE	FERMÉE	La barrière atteint un angle de 0°.
FERMETURE	OUVERTURE	Un véhicule ou un obstacle est détecté dans la zone de passage.


Cas particuliers :
- Si l’accès est refusé, la barrière reste fermée.
- Si aucune autorisation n’est reçue dans les 10 secondes, la demande expire et la barrière reste fermée.
- Si la zone est occupée, la fermeture ne doit pas être engagée ; si une occupation est détectée pendant la fermeture, la barrière doit s’arrêter et se rouvrir.
5.3 Diagramme de séquence — accès autorisé
```mermaid
sequenceDiagram
    participant V as Véhicule
    participant S as sensor_node
    participant C as controller_node
    participant A as Autorisation simulée
    participant B as barrier_node
    participant G as Gazebo
    V->>S: Présence détectée
    S->>C: /parking/vehicle_detected = true
    A->>C: /parking/access_granted = true
    C->>B: /parking/barrier_command = OPEN
    B->>G: Consigne d'ouverture
    Note over C,G: La barrière atteint 90° et reste ouverte pendant le passage
    S->>C: /parking/zone_occupied = false
    Note over C: La zone reste libre pendant 2 secondes
    C->>B: /parking/barrier_command = CLOSE
    B->>G: Consigne de fermeture
    Note over C,G: La barrière revient à 0°
    C-->>C: État logique = FERMÉE
```
Ce diagramme illustre le scénario nominal. Le scénario de sécurité (détection d’un obstacle pendant la fermeture) est traité par la transition FERMETURE vers OUVERTURE décrite dans la machine à états.
6. Conception de l’environnement Gazebo
Élément simulé	Fonction	Points de conception
Monde du parking	Représenter la zone d’accès	Sol, entrée et zone de passage clairement définis.
Véhicule	Représenter l’objet qui demande l’accès	Modèle mobile placé devant la barrière puis déplacé dans la zone.
Barrière	Contrôler le passage	Modèle articulé avec un axe de rotation et des positions limites de 0° et 90°.
Détecteur d’entrée	Détecter l’arrivée du véhicule	Zone de détection placée avant la barrière.
Détecteur de passage	Détecter un véhicule ou un obstacle	Zone de détection couvrant le passage.


La géométrie, les dimensions, les positions et les modèles exacts seront définis pendant la modélisation. Ils ne sont pas fixés par le cahier des charges actuel.
7. Organisation logicielle proposée
parking_intelligent_ws/
└── src/
    └── parking_access/
        ├── package.xml
        ├── setup.py
        ├── setup.cfg
        ├── resource/
        ├── parking_access/
        │   ├── __init__.py
        │   ├── sensor_node.py
        │   ├── controller_node.py
        │   └── barrier_node.py
        ├── launch/
        │   └── parking_simulation.launch.py
        ├── worlds/
        │   └── parking.world
        ├── models/
        │   ├── vehicle/
        │   └── barrier/
        └── config/
            └── parameters.yaml
Fichier / dossier	Responsabilité
sensor_node.py	Acquisition et publication des états de détection.
controller_node.py	Logique de décision, temporisations et machine à états.
barrier_node.py	Traduction des commandes en mouvement dans Gazebo.
launch/	Démarrage coordonné des nœuds et de la simulation.
worlds/	Description du monde de parking.
models/	Modèles du véhicule et de la barrière.
config/	Paramètres configurables, notamment les temporisations.


Cette arborescence est une proposition et pourra être adaptée à la structure réelle du workspace.
8. Paramètres de conception
Paramètre	Valeur prévue	Utilisation
Angle fermé	0°	Position de la barrière fermée.
Angle ouvert	90°	Position de la barrière ouverte.
Délai de zone libre	2 s	Durée de liberté de la zone avant fermeture.
Délai d’autorisation	10 s	Durée maximale d’attente d’une autorisation.


Ces valeurs reprennent le cahier des charges. Les paramètres devront être configurables dans ROS 2 afin de faciliter les essais.
9. Stratégie d’intégration
1. Vérifier séparément le lancement du monde Gazebo et la présence des modèles.
2. Vérifier que les capteurs simulés produisent les états attendus.
3. Vérifier la publication et la réception des topics ROS 2.
4. Tester le contrôleur avec des valeurs de détection et d’autorisation simulées.
5. Vérifier que barrier_node commande correctement l’articulation.
6. Connecter l’ensemble et exécuter les scénarios du cahier des charges.
Les tests fonctionnels à réaliser sont ceux définis dans le cahier des charges : absence de véhicule, accès autorisé, accès refusé, passage du véhicule, zone libre pendant 2 secondes et obstacle pendant la fermeture.
10. Points techniques à confirmer pendant la réalisation
- Le modèle exact des capteurs et la méthode de lecture de leurs données dans Gazebo.
- Le mécanisme retenu pour commander l’articulation de la barrière.
- Le pont ROS-Gazebo et les topics Gazebo effectivement nécessaires.
- La méthode de retour de position permettant de confirmer les angles de 0° et 90°.
- La méthode de publication de l’autorisation simulée (commande ROS 2 ou script de test).
Ces points sont volontairement indiqués comme choix à confirmer : ils ne doivent pas être présentés comme déjà implémentés.
11. Conclusion
Cette conception organise le système autour de trois nœuds ROS 2 complémentaires : acquisition des détections, décision et commande de la barrière. Les topics définissent les échanges entre les nœuds, tandis que la machine à états décrit le comportement attendu. Gazebo Harmonic servira à représenter le parking, le véhicule, les capteurs et la barrière articulée.

Cette architecture constitue la base technique de la prochaine étape : la réalisation du package ROS 2, l’intégration avec Gazebo et la validation des scénarios.
