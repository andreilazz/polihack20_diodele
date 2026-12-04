# Module de server

Modulele planificate acoperă regulile comune mai multor ecrane. Limitarea accesului la date și modificarea soldului se vor aplica pe server.

| Modul | Responsabilitate |
| --- | --- |
| `accounts` | Autentificare, profil și acordarea creditelor de bun venit la înregistrare |
| `listings` | Oferte de predare, cereri de ajutor și căutare după materie sau hobby |
| `mentors` | Verificarea competențelor, dovezi păstrate privat, evaluări și progresul în rang |
| `sessions` | Rezervări, participanți, anulări și confirmarea finalizării |
| `credits` | Solduri, registrul tranzacțiilor, blocarea creditelor și împărțirea costului între participanți |
| `messaging` | Conversații și acces în funcție de rezervare sau de cererea acceptată |
| `study-squads` | Grupuri de studiu, membri și invitații |

Rezervarea și blocarea creditelor vor face parte din aceeași tranzacție. Finalizarea va elibera creditele către mentor o singură dată, inclusiv dacă o confirmare este retrimisă. Pentru anulări, deblocarea sumelor va urma regulile de anulare ale sesiunii.
