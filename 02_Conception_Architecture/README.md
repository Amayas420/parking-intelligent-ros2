CONCEPTION ET ARCHITECTURE
Contrôle d’accès intelligent à un parking
Technologies : ROS 2 Jazzy – Gazebo Harmonic – Python

1. Présentation
Ce document complète le cahier des charges. Il présente l’organisation technique prévue du système et la communication entre ses composants. Certains détails, comme le choix exact des capteurs et de l’interface de commande de la barrière dans Gazebo, seront confirmés pendant la réalisation.

2. Architecture générale
Le système comprend trois nœuds ROS 2 :
- sensor_node : récupère les informations des capteurs et détecte les véhicules ou obstacles.
- controller_node : prend les décisions selon les règles du système.
- barrier_node : reçoit les ordres et commande la barrière dans Gazebo.
Gazebo représente le parking, le véhicule, les capteurs et la barrière.
```mermaid
flowchart TD
    A["Capteurs simulés dans Gazebo"] --> B["sensor_node"]
    B --> C["controller_node"]
    D["Autorisation d'accès simulée"] --> C
    C --> E["barrier_node"]
    E --> F["Barrière dans Gazebo"]
```

3. Rôle des nœuds ROS 2
3.1 sensor_node — Détection
Il récupère les informations des capteurs simulés et publie :
- /parking/vehicle_detected (std_msgs/Bool) : véhicule détecté à l’entrée.
- /parking/zone_occupied (std_msgs/Bool) : zone occupée par un véhicule ou un obstacle.
true signifie qu’une présence est détectée ; false signifie que la zone est libre.
3.2 controller_node — Décision
Il reçoit les détections et l’autorisation d’accès, puis décide d’ouvrir ou de fermer la barrière.
Topics reçus :
- /parking/vehicle_detected (std_msgs/Bool)
- /parking/zone_occupied (std_msgs/Bool)
- /parking/access_granted (std_msgs/Bool)
Topics publiés :
- /parking/barrier_command (std_msgs/String)
- /parking/barrier_state (std_msgs/String)
L’autorisation sera simulée par une commande logicielle ou un script de test.
3.3 barrier_node — Commande de la barrière
Il reçoit /parking/barrier_command :
- OPEN : ouvrir la barrière ;
- CLOSE : fermer la barrière.
Les positions prévues sont de 0° lorsque la barrière est fermée et de 90° lorsqu’elle est ouverte. Le mécanisme exact de commande sera choisi pendant l’intégration avec Gazebo.

4. Communications ROS 2
Topic	Type	Émetteur	Récepteur	Fonction
/parking/vehicle_detected	std_msgs/Bool	sensor_node	controller_node	Détection d’un véhicule.
/parking/zone_occupied	std_msgs/Bool	sensor_node	controller_node	Détection d’une présence dans la zone.
/parking/access_granted	std_msgs/Bool	Commande ou script	controller_node	Autorisation ou refus d’accès.
/parking/barrier_command	std_msgs/String	controller_node	barrier_node	Ordre OPEN ou CLOSE.
/parking/barrier_state	std_msgs/String	controller_node	Outils ROS 2	État logique de la barrière.


5. Fonctionnement de la barrière
La barrière utilise quatre états :
- FERMÉE : elle attend un véhicule et une autorisation.
- OUVERTURE : elle se déplace vers 90°.
- OUVERTE : elle reste ouverte pendant le passage.
- FERMETURE : elle revient vers 0°.
Machine à états
État actuel	État suivant	Condition
FERMÉE	OUVERTURE	Un véhicule est détecté et l’accès est autorisé.
OUVERTURE	OUVERTE	La barrière atteint 90°.
OUVERTE	FERMETURE	La zone reste libre pendant 2 secondes.
FERMETURE	FERMÉE	La barrière atteint 0°.
FERMETURE	OUVERTURE	Un véhicule ou un obstacle est détecté dans la zone.


Règles complémentaires :
- Si l’accès est refusé, la barrière reste fermée.
- Si aucune autorisation n’est reçue après 10 secondes, la demande expire.
- Si un obstacle est détecté pendant la fermeture, la barrière doit s’arrêter et se rouvrir.
Séquence d’un accès autorisé
```mermaid
sequenceDiagram
    participant V as Véhicule
    participant S as sensor_node
    participant C as controller_node
    participant A as Autorisation simulée
    participant B as barrier_node
    participant G as Gazebo
    V->>S: Arrivée devant la barrière
    S->>C: Véhicule détecté
    A->>C: Accès autorisé
    C->>B: OPEN
    B->>G: Commande d'ouverture
    Note over C,G: La barrière atteint 90°
    S->>C: Zone libre
    Note over C: Attendre 2 secondes
    C->>B: CLOSE
    B->>G: Commande de fermeture
    Note over C,G: La barrière revient à 0°
```
6. Environnement Gazebo prévu
Élément	Fonction
Monde du parking	Représenter l’entrée et la zone de passage.
Véhicule	Simuler l’arrivée et le passage.
Barrière articulée	Bloquer ou autoriser le passage.
Détecteur d’entrée	Détecter l’arrivée du véhicule.
Détecteur de passage	Détecter un véhicule ou un obstacle.

Les dimensions, positions et modèles exacts seront définis pendant la modélisation.

7. Organisation du package ROS 2
parking_intelligent_ws/
└── src/
    └── parking_access/
        ├── package.xml
        ├── setup.py
        ├── parking_access/
        │   ├── sensor_node.py
        │   ├── controller_node.py
        │   └── barrier_node.py
        ├── launch/
        │   └── parking_simulation.launch.py
        ├── worlds/
        ├── models/
        └── config/
            └── parameters.yaml
   
- sensor_node.py : lecture des détections.
- controller_node.py : décisions et machine à états.
- barrier_node.py : commande de la barrière.
- launch/ : lancement des nœuds et de la simulation.
- worlds/ et models/ : environnement et objets Gazebo.
- config/ : paramètres du système.

8. Paramètres principaux
Paramètre	Valeur prévue
Angle de fermeture	0°
Angle d’ouverture	90°
Attente avant fermeture	2 secondes
Attente maximale d’autorisation	10 secondes


9. Étapes d’intégration prévues
1. Créer le parking et les modèles dans Gazebo.
2. Mettre en place les capteurs simulés.
3. Développer et tester les nœuds ROS 2.
4. Vérifier les communications entre les nœuds.
5. Commander la barrière depuis ROS 2.
6. Tester l’accès autorisé, l’accès refusé et la détection d’un obstacle.

10. Points à confirmer
Pendant la réalisation, il faudra choisir et vérifier :
- le type exact des capteurs simulés ;
- la méthode d’échange des données entre Gazebo et ROS 2 ;
- le mécanisme de commande de la barrière ;
- la méthode de vérification des positions 0° et 90°.

11. Conclusion
Cette conception définit une architecture composée de trois nœuds ROS 2 : détection, décision et commande de la barrière. Elle précise leurs communications, les états de fonctionnement et les éléments prévus dans Gazebo. Elle servira de base à la programmation, à l’intégration et aux tests du système.
