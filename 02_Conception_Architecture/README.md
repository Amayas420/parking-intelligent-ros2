Contrôle d'accès intelligent à un parking — ROS 2 & Gazebo
1. Présentation du projet
Ce projet consiste à concevoir et simuler sous ROS 2 Jazzy et Gazebo Harmonic un système intelligent de contrôle d'accès à un parking.
Le système détecte l'arrivée d'un véhicule, traite une autorisation d'accès simulée, commande l'ouverture ou la fermeture d'une barrière et sécurise le passage lorsqu'un obstacle est détecté.
La réalisation est effectuée entièrement en simulation, sans matériel électronique.

2. Objectifs
- Détecter un véhicule à l'entrée du parking.
- Simuler une décision d'autorisation ou de refus d'accès.
- Commander la barrière entre 0° (fermée) et 90° (ouverte).
- Maintenir la barrière ouverte tant que la zone de passage est occupée.
- Fermer la barrière après 2 secondes de zone libre.
- Arrêter la fermeture et rouvrir la barrière si un obstacle est détecté.
Le délai de fermeture de 2 secondes est prévu comme paramètre ROS 2 modifiable. Si aucune autorisation n'est reçue après 10 secondes, la demande expire et la barrière reste fermée.

3. Outils et technologies
- Ubuntu 24.04
- ROS 2 Jazzy
- Gazebo Harmonic
- Python avec rclpy
- Modèles et monde Gazebo au format SDF
- ros_gz_bridge pour la communication entre ROS 2 et Gazebo
- RViz 2 (facultatif)

4. Conception et architecture du système
L'architecture proposée repose sur trois nœuds ROS 2 Python qui communiquent à travers des topics.
```mermaid

flowchart TB
    subgraph G["Environnement Gazebo"]
        V["Véhicule simulé"]
        S1["Détection à l'entrée"]
        S2["Détection de présence / obstacle"]
        B["Barrière avec articulation"]
    end

    subgraph R["Système ROS 2"]
        SN["sensor_node"]
        CN["controller_node<br/>Machine à états"]
        BN["barrier_node"]
    end

    S1 -->|"vehicle_detected"| SN
    S2 -->|"zone_occupied"| SN
    SN -->|"états des capteurs"| CN
    CN -->|"barrier_command : OPEN / CLOSE"| BN
    BN -->|"commande de l'articulation"| B
    B -.->|"état / retour simulé"| BN
    V --> S1
    V --> S2
```
4.1. Description des nœuds
| Nœud | Responsabilité |
|---|---|
| `sensor_node` | Lit les informations des capteurs simulés : présence d'un véhicule à l'entrée et occupation de la zone de passage. |
| `controller_node` | Contient la logique de décision et la machine à états. Il décide d'ouvrir, de maintenir ouverte ou de fermer la barrière. |
| `barrier_node` | Reçoit les commandes et transmet l'angle souhaité à l'articulation de la barrière dans Gazebo. |


4.2. Topics ROS 2
| Topic | Type de message | Rôle |
|---|---|---|
| `/parking/vehicle_detected` | `std_msgs/Bool` | Indique si un véhicule est détecté devant la barrière. |
| `/parking/zone_occupied` | `std_msgs/Bool` | Indique si un véhicule ou un obstacle occupe la zone de passage. |
| `/parking/access_granted` | `std_msgs/Bool` | Indique si l'accès est autorisé (`true`) ou refusé (`false`). |
| `/parking/barrier_command` | `std_msgs/String` | Transmet la commande `OPEN` ou `CLOSE`. |
| `/parking/barrier_state` | `std_msgs/String` | Publie l'état de la barrière pour le suivi dans le terminal. |

5. Machine à états de la barrière
| État actuel | État suivant | Condition de transition |
|---|---|---|
| FERMÉE | OUVERTURE | Un véhicule est détecté et l'accès est autorisé. |
| OUVERTURE | OUVERTE | La barrière atteint un angle de 90°. |
| OUVERTE | FERMETURE | La zone de passage reste libre pendant 2 secondes. |
| FERMETURE | FERMÉE | La barrière atteint un angle de 0°. |
| FERMETURE | OUVERTURE | Un véhicule ou un obstacle est détecté dans la zone de passage. |

6. Scénarios de validation prévus
| Test | Résultat attendu |
|---|---|
| Aucun véhicule | La barrière reste fermée. |
| Véhicule détecté et accès autorisé | La barrière s'ouvre. |
| Véhicule détecté et accès refusé | La barrière reste fermée. |
| Véhicule en train de passer | La barrière reste ouverte. |
| Zone libre pendant 2 secondes | La barrière se ferme. |
| Obstacle pendant la fermeture | La barrière s'arrête et se rouvre. |


7. Organisation prévisionnelle du dépôt
parking_access_ros2/
├── README.md
├── docs/
│   ├── architecture.md
│   └── cahier_des_charges.pdf
├── src/
│   └── parking_access/
│       ├── package.xml
│       ├── setup.py
│       ├── setup.cfg
│       ├── resource/
│       ├── parking_access/
│       │   ├── __init__.py
│       │   ├── sensor_node.py
│       │   ├── controller_node.py
│       │   └── barrier_node.py
│       ├── launch/
│       ├── worlds/
│       └── models/
└── tests/

8. Plan de réalisation
. Créer le workspace et le package ROS 2.
. Modéliser le parking, le véhicule, la barrière et les capteurs dans Gazebo.
. Mettre en place la communication entre Gazebo et ROS 2 avec ros_gz_bridge.
. Programmer les trois nœuds Python.
. Implémenter et vérifier la machine à états.
. Exécuter les six scénarios de validation.
. Préparer le lancement et la démonstration du système.

9. Livrables attendus
- Package ROS 2 avec les nœuds Python.
- Monde et modèles Gazebo.
- Fichier de lancement (launch).
- Scénarios de test.
- Documentation technique décrivant l'architecture, les topics et l'utilisation.
- Démonstration en simulation.

10. Conclusion
Ce projet met en application les concepts de robotique et de systèmes intelligents à travers la conception d'un contrôle d'accès automatisé. Il permet d'étudier la communication entre les nœuds ROS 2, la détection simulée, la prise de décision et la commande d'un mécanisme dans un environnement 3D.
