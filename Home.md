**Oplossen van een conflict tijdens merge van develop naar main**

B) Robuust (aanrader bij protected branches)

**1. Maak tijdelijke branch vanaf develop:**
chore/resolve-develop-vs-main

**2. PR: base = chore/resolve-develop-vs-main, compare = main**
(je haalt main in je chore-branch)

**3. Resolve conflicts **
(gebruik exact de twee bestanden hierboven) → Commit merge → checks groen → Merge.

4. PR: base = develop, compare = chore/resolve-develop-vs-main → Squash & merge
(develop is nu gelijkgetrokken met main)

5. Terug naar je release-PR develop → main → Update branch → nu zonder conflicts → Squash & merge.

Opruimen: verwijder chore/resolve-develop-vs-main.
