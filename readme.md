<div align="center">
  <img src="./banner.svg" alt="Ethan Burnet — Architecture Système, Réseau & Cybersécurité" width="100%" />
</div>

<br />

<div align="center">
  <a href="https://www.linkedin.com/in/ethan-burnet"><strong>LinkedIn</strong></a> &nbsp;·&nbsp;
  <a href="mailto:ethan.burnet.jaulmes@gmail.com"><strong>ethan.burnet.jaulmes@gmail.com</strong></a> &nbsp;·&nbsp;
  <span>Niort &amp; Angoulême, France</span>
</div>

<br />

Étudiant à l'**École 42** (tronc commun validé, spécialisation **Architecture Système & Réseau — RNCP 7**), je conçois, automatise et sécurise des environnements techniques en partant du fonctionnement bas niveau (noyau, gestion mémoire, binaires) jusqu'au déploiement et à la supervision en production (expérience DevOps / MCO chez **MAIF Digital Factory**).

<br />

<div align="center">
  <img src="./skills.svg" alt="Socle Technique — Système, Réseau, Sécurité, Cloud, Observabilité & Langages" width="100%" />
</div>

---

### Projets Sélectionnés

<table>
  <tr>
    <td width="50%" valign="top">
      <code>[SEC]</code> &nbsp;<a href="https://github.com/ethanBrnt/Piscine_cyber"><strong>ft_otp — Générateur TOTP Chiffré</strong></a><br /><br />
      Implémentation en ligne de commande du standard <strong>RFC 6238</strong> (module <em>Piscine Cybersécurité</em>). Stockage sécurisé de la clé secrète par chiffrement authentifié et génération de QR code d'enrôlement.<br /><br />
      <kbd>Go</kbd> <kbd>AES-GCM</kbd> <kbd>RFC 6238</kbd> <kbd>CLI</kbd>
    </td>
    <td width="50%" valign="top">
      <code>[SYS]</code> &nbsp;<a href="https://github.com/ethanBrnt/malloc"><strong>ft_malloc — Allocateur Mémoire Noyau</strong></a><br /><br />
      Réimplémentation complète de <code>malloc</code>, <code>free</code> et <code>realloc</code> sans <code>libc</code>. Gestion directe des pages mémoire, alignement et limitation de la fragmentation du tas.<br /><br />
      <kbd>C</kbd> <kbd>mmap / munmap</kbd> <kbd>Heap</kbd> <kbd>Linux</kbd>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <code>[SEC]</code> &nbsp;<a href="https://github.com/ethanBrnt/Piscine_cyber"><strong>Arachnida — OSINT &amp; Analyse EXIF</strong></a><br /><br />
      Double outillage d'investigation (module <em>Piscine Cybersécurité</em>) : scraper web récursif avec déduplication <strong>SHA-256</strong> et interface graphique d'inspection de métadonnées EXIF.<br /><br />
      <kbd>Python</kbd> <kbd>Pillow</kbd> <kbd>CustomTkinter</kbd> <kbd>SHA-256</kbd>
    </td>
    <td width="50%" valign="top">
      <code>[SYS]</code> &nbsp;<a href="https://github.com/ethanBrnt/minishell"><strong>Minishell — Interpréteur Unix</strong></a><br /><br />
      Création d'un shell POSIX complet : cycle de vie des processus fils, pipelines multiples, redirections d'entrées/sorties, signaux et variables d'environnement.<br /><br />
      <kbd>C</kbd> <kbd>fork / execve</kbd> <kbd>pipe / dup2</kbd> <kbd>POSIX</kbd>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <code>[INFRA]</code> &nbsp;<a href="https://github.com/ethanBrnt/IOT"><strong>Inception-of-Things — Cluster K3s &amp; GitOps</strong></a><br /><br />
      Provisionnement de machines virtuelles sous <strong>Vagrant</strong> et déploiement d'un cluster <strong>K3s</strong> (nœuds serveur/agent et routage Ingress multi-applications), suivi d'une infrastructure <strong>K3d</strong> synchronisée en continu par <strong>ArgoCD</strong>.<br /><br />
      <kbd>K3s / K3d</kbd> <kbd>Vagrant</kbd> <kbd>ArgoCD</kbd> <kbd>Traefik</kbd>
    </td>
    <td width="50%" valign="top">
      <code>[INFRA]</code> &nbsp;<a href="https://github.com/ethanBrnt/Inception"><strong>Inception — Infrastructure Docker Isolée</strong></a><br /><br />
      Architecture web multi-conteneurs construite depuis des images Linux minimales : reverse-proxy <strong>Nginx (TLS)</strong>, WordPress/PHP-FPM et base MariaDB persistante sur réseau interne isolé.<br /><br />
      <kbd>Docker</kbd> <kbd>Nginx</kbd> <kbd>TLS</kbd> <kbd>MariaDB</kbd>
    </td>
  </tr>
</table>

<br />

<details>
  <summary><strong>Voir les autres projets (Sécurité binaire, Réseau, Système &amp; C++)</strong></summary>
  <br />
  <table>
    <tr>
      <th align="left" width="28%">Projet</th>
      <th align="left" width="12%">Domaine</th>
      <th align="left">Description &amp; Stack</th>
    </tr>
    <tr>
      <td><a href="https://github.com/ethanBrnt/Piscine_cyber"><strong>ft_onion</strong></a></td>
      <td><code>[SEC]</code></td>
      <td>Serveur web Nginx conteneurisé sous Docker et exposé exclusivement comme service caché Tor (<code>torrc</code>) — <kbd>Docker</kbd> <kbd>Nginx</kbd> <kbd>Tor</kbd></td>
    </tr>
    <tr>
      <td><a href="https://github.com/ethanBrnt/override"><strong>OverRide</strong></a> &amp; <a href="https://github.com/ethanBrnt/rainfall"><strong>RainFall</strong></a></td>
      <td><code>[SEC]</code></td>
      <td>Analyse statique et dynamique de binaires ELF 32/64 bits, exploitation de vulnérabilités (Buffer Overflow, Format String) — <kbd>C</kbd> <kbd>ASM x86-64</kbd> <kbd>GDB</kbd></td>
    </tr>
    <!-- <tr>
      <td><a href="https://github.com/ethanBrnt/darkly"><strong>Darkly</strong></a></td>
      <td><code>[SEC]</code></td>
      <td>Audit de sécurité web OWASP Top 10 (SQLi, XSS, Path Traversal, Upload, contrôle d'accès) et remédiations — <kbd>HTTP</kbd> <kbd>SQL</kbd> <kbd>OWASP</kbd></td>
    </tr> -->
    <tr>
      <td><a href="https://github.com/ethanBrnt/ft_ping"><strong>ft_ping</strong></a></td>
      <td><code>[NET]</code></td>
      <td>Utilitaire réseau ICMP en raw sockets avec résolution DNS, calcul de checksum et statistiques RTT — <kbd>C</kbd> <kbd>Raw Sockets</kbd> <kbd>ICMP</kbd></td>
    </tr>
    <tr>
      <td><a href="https://github.com/ethanBrnt/ft_irc"><strong>ft_irc</strong></a></td>
      <td><code>[NET]</code></td>
      <td>Serveur IRC multi-clients non bloquant basé sur <code>poll()</code> (canaux, modes opérateurs, messagerie) — <kbd>C++98</kbd> <kbd>TCP/IP</kbd> <kbd>poll()</kbd></td>
    </tr>
    <tr>
      <td><a href="https://github.com/ethanBrnt/ft_nm"><strong>ft_nm</strong></a></td>
      <td><code>[SYS]</code></td>
      <td>Parsing d'en-têtes binaires ELF 32/64 bits et extraction des tables de symboles via <code>mmap</code> — <kbd>C</kbd> <kbd>ELF</kbd> <kbd>Linux</kbd></td>
    </tr>
    <tr>
      <td><a href="https://github.com/ethanBrnt/libasm"><strong>libasm</strong></a></td>
      <td><code>[SYS]</code></td>
      <td>Réécriture de fonctions standards de la <code>libc</code> selon la convention System V AMD64 — <kbd>NASM</kbd> <kbd>x86-64</kbd> <kbd>C</kbd></td>
    </tr>
    <tr>
      <td><a href="https://github.com/ethanBrnt/philosopher"><strong>Philosophers</strong></a></td>
      <td><code>[SYS]</code></td>
      <td>Programmation concurrente, synchronisation par mutex et prévention des deadlocks — <kbd>C</kbd> <kbd>pthread</kbd> <kbd>Mutex</kbd></td>
    </tr>
    <tr>
      <td><a href="https://github.com/ethanBrnt/pipex"><strong>pipex</strong></a></td>
      <td><code>[SYS]</code></td>
      <td>Reproduction des tubes anonymes et redirections de descripteurs Unix — <kbd>C</kbd> <kbd>pipe</kbd> <kbd>fork</kbd> <kbd>dup2</kbd></td>
    </tr>
    <tr>
      <td><a href="https://github.com/ethanBrnt/cpp09"><strong>Modules C++ (00 à 09)</strong></a></td>
      <td><code>[DEV]</code></td>
      <td>Programmation orientée objet, polymorphisme, exceptions, casts, templates et algorithmes STL — <kbd>C++98</kbd> <kbd>STL</kbd></td>
    </tr>
    <tr>
      <td><a href="https://github.com/ethanBrnt/cube3d"><strong>cub3D</strong></a> &amp; <a href="https://github.com/ethanBrnt/SoLong"><strong>so_long</strong></a></td>
      <td><code>[GFX]</code></td>
      <td>Moteur graphique 3D par raycasting (algorithme DDA) et jeu 2D avec validation de carte (Flood Fill) — <kbd>C</kbd> <kbd>MiniLibX</kbd></td>
    </tr>
    <tr>
      <td><a href="https://github.com/ethanBrnt/push_swap"><strong>push_swap</strong></a></td>
      <td><code>[ALGO]</code></td>
      <td>Tri algorithmique sous contraintes d'opérations par normalisation et Radix Sort binaire — <kbd>C</kbd> <kbd>Radix Sort</kbd></td>
    </tr>
    <tr>
      <td><a href="https://github.com/ethanBrnt/libft"><strong>Libft</strong></a> · <a href="https://github.com/ethanBrnt/printf-42"><strong>ft_printf</strong></a> · <a href="https://github.com/ethanBrnt/GetNextLine42"><strong>GNL</strong></a></td>
      <td><code>[CORE]</code></td>
      <td>Bibliothèque C personnelle, fonctions variadiques et lecture bufferisée multi-descripteurs — <kbd>C</kbd> <kbd>Makefile</kbd></td>
    </tr>
  </table>
</details>