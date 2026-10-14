# Pripájanie na server cez VS code

Cez VS code vľavo sa treba pripojiť na SSH hosta.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/bdf8e3be-0902-4abe-990f-974cfdb4de9a" />

V prípade, že v zozname nieje je tvoj server pridaj si ho:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/0fea2b5e-0cc6-4e85-8a43-4fd5d75b9707" />

Údaje sa zadávaju príkazom

```
ssh USER@URL_ALEBO_UPn

# Napr.
ssh admin@192.168.1.5
```

Viď:
<img width="500" alt="image" src="https://github.com/user-attachments/assets/691b7cc9-8f68-4e41-9f24-82191ea5c1ac" />

Aplikácia momentálne je na VM nainštalovaná na porte 8080. V službách beží tzv. Nginx ktorý zabezpečuje SSL certifikát cez let's encrypt. A automaticky čo príde na port 443 (t.j. https://www.tvojastranka.sk) prehandluje na 8080.

# Správa servicu

Aplikácia na VM musí byť nainštalovaná ako service.

