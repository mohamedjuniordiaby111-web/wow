<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>E-Portfolio • Mohamed Junior Diaby</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;600;700&display=swap');

        :root {
            --bg-dark: #090d16;
            --bg-card: rgba(15, 23, 42, 0.88);
            --accent-cyan: #00f0ff;
            --accent-pink: #ff007b;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --border-glow: rgba(0, 240, 255, 0.25);
        }

        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: 'Poppins', sans-serif;
            background: var(--bg-dark);
            color: var(--text-main);
            overflow-x: hidden;
            line-height: 1.6;
        }

        .anime-bg {
            position: fixed;
            top: 0; left: 0;
            width: 100%; height: 100%;
            z-index: -1;
            background: radial-gradient(circle at top right, #1e1b4b 0%, #090d16 55%, #05080f 100%);
        }

        header {
            background: rgba(9, 13, 22, 0.92);
            backdrop-filter: blur(14px);
            padding: 16px 32px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            box-shadow: 0 4px 25px rgba(0, 0, 0, 0.5);
            border-bottom: 1px solid var(--border-glow);
            position: sticky;
            top: 0;
            z-index: 100;
            flex-wrap: wrap;
            gap: 15px;
        }

        .header-left {
            display: flex;
            align-items: center;
            gap: 18px;
        }

        .brand-logo {
            color: var(--accent-cyan);
            margin: 0;
            font-family: 'JetBrains Mono', monospace;
            font-size: 1.15rem;
            font-weight: 700;
            letter-spacing: 1px;
        }

        .social-links-container {
            display: flex;
            gap: 12px;
        }

        .social-link {
            text-decoration: none;
            color: var(--text-muted);
            font-size: 1.25rem;
            transition: all 0.25s ease;
        }

        .social-link:hover {
            color: var(--accent-cyan);
            transform: translateY(-2px);
        }

        nav {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
        }

        nav a {
            text-decoration: none;
            color: var(--text-muted);
            font-weight: 500;
            font-size: 0.9rem;
            transition: all 0.25s ease;
            padding: 8px 14px;
            border-radius: 8px;
            cursor: pointer;
        }

        nav a:hover {
            color: #fff;
            background: rgba(255, 255, 255, 0.05);
        }

        nav a.active-link {
            color: var(--accent-cyan);
            background: rgba(0, 240, 255, 0.12);
            border: 1px solid rgba(0, 240, 255, 0.3);
            font-weight: 600;
        }

        main {
            max-width: 1180px;
            margin: 35px auto;
            padding: 0 20px;
        }

        .page {
            display: none;
            animation: fadeIn 0.35s ease;
        }

        .page.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }

        h1, h2, h3 {
            font-family: 'JetBrains Mono', monospace;
            margin-top: 0;
        }

        h1 {
            color: #fff;
            font-size: 2rem;
            margin-bottom: 8px;
            background: linear-gradient(90deg, #fff, var(--accent-cyan));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        h2 {
            color: var(--accent-cyan);
            font-size: 1.4rem;
            margin-bottom: 22px;
            padding-bottom: 12px;
            border-bottom: 1px solid rgba(0, 240, 255, 0.2);
        }

        .card {
            background: var(--bg-card);
            border-radius: 16px;
            padding: 35px;
            margin-bottom: 25px;
            border: 1px solid var(--border-glow);
            box-shadow: 0 10px 35px rgba(0, 0, 0, 0.45);
            backdrop-filter: blur(10px);
        }

        .profile {
            display: flex;
            align-items: center;
            gap: 35px;
            flex-wrap: wrap;
        }

        .anime-illustration {
            width: 185px;
            height: 185px;
            object-fit: cover;
            border-radius: 16px;
            box-shadow: 0 0 25px rgba(0, 240, 255, 0.25);
            border: 2px solid rgba(0, 240, 255, 0.5);
            animation: float 4s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-7px); }
        }

        .badge {
            display: inline-block;
            background: rgba(0, 240, 255, 0.12);
            color: var(--accent-cyan);
            border: 1px solid rgba(0, 240, 255, 0.3);
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-family: 'JetBrains Mono', monospace;
            margin-bottom: 12px;
        }

        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            background: linear-gradient(90deg, #0284c7, #00f0ff);
            padding: 12px 24px;
            border-radius: 8px;
            color: #090d16;
            text-decoration: none;
            font-weight: 700;
            font-size: 0.92rem;
            transition: all 0.25s ease;
            border: none;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(0, 240, 255, 0.3);
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 22px rgba(0, 240, 255, 0.5);
            filter: brightness(1.08);
        }

        .btn-pink {
            background: linear-gradient(90deg, #db2777, #ff007b);
            color: #fff;
            box-shadow: 0 4px 15px rgba(255, 0, 123, 0.3);
        }

        .btn-pink:hover {
            box-shadow: 0 6px 22px rgba(255, 0, 123, 0.5);
        }

        .hacker-skills-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(330px, 1fr));
            gap: 18px;
            margin-top: 20px;
        }

        .skill-module {
            background: rgba(9, 13, 22, 0.85);
            border: 1px solid rgba(148, 163, 184, 0.15);
            border-left: 4px solid var(--accent-cyan);
            border-radius: 10px;
            padding: 20px;
            transition: all 0.25s ease;
        }

        .skill-module:hover {
            transform: translateY(-3px);
            border-color: var(--accent-cyan);
            box-shadow: 0 6px 20px rgba(0, 240, 255, 0.12);
        }

        .skill-code {
            font-family: 'JetBrains Mono', monospace;
            font-size: 0.72rem;
            color: var(--accent-pink);
            font-weight: 700;
            margin-bottom: 6px;
        }

        .skill-title {
            font-size: 1.02rem;
            font-weight: 600;
            color: #fff;
            margin-bottom: 8px;
        }

        .skill-desc {
            font-size: 0.86rem;
            color: var(--text-muted);
            line-height: 1.55;
        }

        .grid-2 {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .item-card {
            background: rgba(9, 13, 22, 0.85);
            border-radius: 12px;
            padding: 24px;
            border: 1px solid rgba(148, 163, 184, 0.15);
            transition: all 0.25s ease;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .item-card:hover {
            transform: translateY(-3px);
            border-color: var(--accent-cyan);
            box-shadow: 0 6px 20px rgba(0, 240, 255, 0.15);
        }

        .item-card h3 {
            color: #fff;
            font-size: 1.05rem;
            margin-bottom: 10px;
        }

        .item-card p {
            color: var(--text-muted);
            font-size: 0.9rem;
            margin-bottom: 18px;
        }

        .veille-box {
            background: rgba(9, 13, 22, 0.85);
            padding: 25px;
            border-left: 4px solid var(--accent-pink);
            border-radius: 10px;
            margin-bottom: 20px;
        }

        .veille-box h3 {
            color: #fff;
            font-size: 1.15rem;
            margin-bottom: 12px;
        }

        .veille-box p {
            color: var(--text-muted);
            font-size: 0.95rem;
            margin-bottom: 12px;
        }

        .table-responsive {
            overflow-x: auto;
            margin: 25px 0;
            border-radius: 10px;
            border: 1px solid rgba(0, 240, 255, 0.25);
        }

        table.synthese-table {
            width: 100%;
            border-collapse: collapse;
            background: rgba(9, 13, 22, 0.9);
            font-size: 0.85rem;
            text-align: left;
        }

        table.synthese-table th, table.synthese-table td {
            padding: 14px 16px;
            border-bottom: 1px solid rgba(148, 163, 184, 0.15);
        }

        table.synthese-table th {
            background: rgba(0, 240, 255, 0.1);
            color: var(--accent-cyan);
            font-family: 'JetBrains Mono', monospace;
            font-size: 0.8rem;
            text-transform: uppercase;
        }

        table.synthese-table tr:hover td {
            background: rgba(255, 255, 255, 0.03);
        }

        .check-mark {
            color: var(--accent-cyan);
            font-weight: bold;
            text-align: center;
        }

        .modal-overlay {
            display: none;
            position: fixed;
            top: 0; left: 0;
            width: 100%; height: 100%;
            background: rgba(0, 0, 0, 0.8);
            backdrop-filter: blur(6px);
            z-index: 1000;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .modal-overlay.open {
            display: flex;
        }

        .modal-content {
            background: #0f172a;
            border: 1px solid var(--accent-cyan);
            border-radius: 14px;
            max-width: 600px;
            width: 100%;
            padding: 30px;
            box-shadow: 0 0 30px rgba(0, 240, 255, 0.25);
            position: relative;
        }

        .modal-close {
            position: absolute;
            top: 18px; right: 20px;
            background: none;
            border: none;
            color: var(--text-muted);
            font-size: 1.5rem;
            cursor: pointer;
        }

        .modal-close:hover {
            color: #fff;
        }

        @media (max-width: 768px) {
            header {
                flex-direction: column;
                align-items: flex-start;
                padding: 15px 20px;
            }
            nav {
                width: 100%;
                gap: 6px;
            }
            nav a {
                font-size: 0.82rem;
                padding: 6px 10px;
            }
            .card {
                padding: 22px;
            }
            .profile {
                flex-direction: column;
                text-align: center;
            }
        }
    </style>
</head>
<body>

<div class="anime-bg"></div>

<header>
    <div class="header-left">
        <span class="brand-logo">root@diaby:~#</span>
        <div class="social-links-container">
            <a href="https://github.com/mohamedjuniordiaby111-web/eportfolio" target="_blank" rel="noopener noreferrer" class="social-link" title="Mon GitHub">💻</a>
            <a href="https://www.linkedin.com/in/mohamed-junior-diaby-64a016370/" target="_blank" rel="noopener noreferrer" class="social-link" title="Mon LinkedIn">🔗</a>
        </div>
    </div>
    <nav id="nav-links">
        <a onclick="showPage('home', this)" class="active-link">Accueil</a>
        <a onclick="showPage('competences', this)">Compétences Hacki</a>
        <a onclick="showPage('certifications', this)">Certifications</a>
        <a onclick="showPage('projets', this)">Projets</a>
        <a onclick="showPage('veille', this)">Veille</a>
        <a onclick="showPage('synt', this)">Tableau de Synthèse</a>
        <a onclick="showPage('contact', this)">Contact</a>
    </nav>
</header>

<main>
    <!-- ACCUEIL -->
    <section id="home" class="page active card">
        <div class="profile">
            <img class="anime-illustration" src="https://www.univers-otaku.com/wp-content/uploads/2018/04/products-mug-mug-hunter-x-hunter-hisoka-2-scaled.jpg" alt="Avatar Mohamed Junior Diaby">
            <div style="flex: 1; min-width: 260px;">
                <span class="badge">BTS SIO • OPTION SISR</span>
                <h1>Mohamed Junior Diaby Takoue</h1>
                <p style="color: var(--accent-cyan); font-weight: 600; margin: 5px 0;">Administration Systèmes, Réseaux & Cybersécurité</p>
                <p style="color: var(--text-muted); font-size: 0.92rem; margin: 5px 0 15px 0;">Parcours antérieur : Baccalauréat STMG (Spécialité Gestion et Finance)</p>
                <p>Bienvenue sur mon E-Portfolio professionnel. Vous y retrouverez l'ensemble de mes compétences techniques, mes certifications, mes projets d'infrastructure et mon tableau de synthèse officiel pour l'épreuve E4.</p>
                <div style="display: flex; gap: 12px; flex-wrap: wrap; margin-top: 20px;">
                    <button class="btn" onclick="showPage('competences', document.querySelectorAll('#nav-links a')[1])">Explorer mes compétences</button>
                    <button class="btn btn-pink" onclick="showPage('synt', document.querySelectorAll('#nav-links a')[5])">Accéder au Tableau de Synthèse</button>
                </div>
            </div>
        </div>
    </section>

    <!-- COMPÉTENCES HACKI -->
    <section id="competences" class="page card">
        <h2>⚡ Matrice des Compétences (Hacki Edition)</h2>
        <p style="color: var(--text-muted); margin-bottom: 20px;">Référentiel complet des compétences techniques et opérationnelles couvertes dans le cadre de ma formation BTS SIO SISR :</p>
        
        <div class="hacker-skills-container">
            <div class="skill-module">
                <div class="skill-code">MODULE #01 • ARCHITECTURE & CAHIER DES CHARGES</div>
                <div class="skill-title">Schémas Fonctionnels, Systèmes & Réseaux</div>
                <div class="skill-desc">Conception de schémas d'architecture fonctionnelle, d'infrastructure (VM, OS) et d'architecture logique/physique (adressage IP, rôles des serveurs).</div>
            </div>
            <div class="skill-module">
                <div class="skill-code">MODULE #02 • CONTRÔLE D'ACCÈS & IDENTITÉ</div>
                <div class="skill-title">Authentification & Annuaires</div>
                <div class="skill-desc">Déploiement de services d'authentification centralisés, portail captif, gestion des comptes utilisateurs et administration d'annuaires.</div>
            </div>
            <div class="skill-module">
                <div class="skill-code">MODULE #03 • BASES DE DONNÉES</div>
                <div class="skill-title">Administration SGBD (MariaDB / SQL)</div>
                <div class="skill-desc">Installation, sécurisation et maintenance de systèmes de gestion de bases de données relationnelles (MariaDB) pour les services applicatifs.</div>
            </div>
            <div class="skill-module">
                <div class="skill-code">MODULE #04 • SÉCURITÉ PÉRIMÉTRIQUE</div>
                <div class="skill-title">Accès Internet & Cloisonnement Réseau</div>
                <div class="skill-desc">Sécurisation des accès Internet, segmentation en plusieurs périmètres de sécurité (VLAN, DMZ), routage inter-VLAN et filtrage par pare-feu.</div>
            </div>
            <div class="skill-module">
                <div class="skill-code">MODULE #05 • COLLABORATION & MOBILITÉ</div>
                <div class="skill-title">NextCloud & Terminaux Mobiles</div>
                <div class="skill-desc">Mise en œuvre d'un environnement collaboratif souverain (NextCloud) et intégration sécurisée des terminaux mobiles sur le réseau Wi-Fi.</div>
            </div>
            <div class="skill-module">
                <div class="skill-code">MODULE #06 • ENVIRONNEMENTS HÉTÉROGÈNES</div>
                <div class="skill-title">Serveurs Linux & Windows Server (AD / GPO)</div>
                <div class="skill-desc">Administration mixte de serveurs Debian/Ubuntu et Windows Server avec déploiement d'Active Directory et application de stratégies de groupe (GPO).</div>
            </div>
            <div class="skill-module">
                <div class="skill-code">MODULE #07 • CONTINUITÉ & SAUVEGARDE</div>
                <div class="skill-title">Backup & Haute Disponibilité</div>
                <div class="skill-desc">Plans de sauvegarde multi-supports (Proxmox VM, BackupManager OS, Barracuda Cloud), clustering haute disponibilité (Proxmox HA).</div>
            </div>
            <div class="skill-module">
                <div class="skill-code">MODULE #08 • HABILITATIONS SYSTÈMES</div>
                <div class="skill-title">Sécurisation des Ressources & Droits</div>
                <div class="skill-desc">Gestion fine des permissions et habilitations sur les ressources partagées (ACL, commandes Linux <code>chmod</code>, <code>chown</code>).</div>
            </div>
            <div class="skill-module">
                <div class="skill-code">MODULE #09 • ITSM & GESTION DE PARC</div>
                <div class="skill-title">Incidents, Patrimoine & Configurations (GLPI)</div>
                <div class="skill-desc">Gestion des tickets d'incidents, inventaire automatique du patrimoine informatique sous GLPI et automatisation des configurations.</div>
            </div>
            <div class="skill-module">
                <div class="skill-code">MODULE #10 • CYBERDÉFENSE & ANALYSE</div>
                <div class="skill-title">IDS/IPS, Trafic & Analyse de Trames</div>
                <div class="skill-desc">Détection et prévention d'intrusions (Snort, Suricata), surveillance des flux réseau (ntopNG) et capture/filtrage de trames avec Wireshark.</div>
            </div>
            <div class="skill-module">
                <div class="skill-code">MODULE #11 • CRYPTOGRAPHIE</div>
                <div class="skill-title">(Dé)Chiffrement & Mots de Passe</div>
                <div class="skill-desc">Chiffrement de données, répertoires et flux (GPG, gocryptfs, SSL/TLS, SSH), sécurisation de <code>/etc/passwd</code> et audit de robustesse.</div>
            </div>
            <div class="skill-module">
                <div class="skill-code">MODULE #12 • ACCÈS DISTANT & SCRIPTING</div>
                <div class="skill-title">Administration Distante & Automatisation</div>
                <div class="skill-desc">Connexions inter-sites et administration distante chiffrée (SSH, RDP / Remmina) et écriture de scripts d'administration (Bash, Python, PowerShell).</div>
            </div>
            <div class="skill-module">
                <div class="skill-code">MODULE #13 • SUPERVISION & DÉPLOIEMENT</div>
                <div class="skill-title">Monitoring Alertes & Déploiement OS</div>
                <div class="skill-desc">Supervision de la disponibilité et de la qualité de service avec remontée d'alertes (Zabbix, Nagios) et déploiement automatisé de postes (WDS, Clonezilla).</div>
            </div>
        </div>
    </section>

    <!-- CERTIFICATIONS -->
    <section id="certifications" class="page card">
        <h2>🏆 Certifications & Attestations</h2>
        <p style="color: var(--text-muted); margin-bottom: 20px;">Retrouvez ci-dessous mes certifications professionnelles. Cliquez sur "Consulter" pour ouvrir la fiche détaillée :</p>
        
        <div class="grid-2">
            <div class="item-card">
                <div>
                    <span class="badge">CISCO NETWORKING ACADEMY</span>
                    <h3>Cisco Packet Tracer</h3>
                    <p>Simulation d'architectures réseaux complexes, configuration de routeurs, commutateurs, VLAN et protocoles de routage.</p>
                </div>
                <button class="btn" onclick="openCertModal('Cisco Packet Tracer', 'Certification Cisco Networking Academy validant la maîtrise de la conception, de la simulation et du dépannage d’infrastructures réseaux (VLAN, routage statique/dynamique, DHCP, DNS).', 'Cisco_Packet_Tracer.pdf')">Consulter</button>
            </div>

            <div class="item-card">
                <div>
                    <span class="badge">ANSSI • CYBERSÉCURITÉ</span>
                    <h3>Méthode EBIOS Risk Manager</h3>
                    <p>Analyse et gestion des risques numériques selon le référentiel de l'ANSSI : identification des biens supports et scénarios de menace.</p>
                </div>
                <button class="btn" onclick="openCertModal('Méthode EBIOS (ANSSI)', 'Attestation de maîtrise de la méthode d’appréciation et de traitement des risques numériques EBIOS Risk Manager.', 'EBIOS.pdf')">Consulter</button>
            </div>

            <div class="item-card">
                <div>
                    <span class="badge">CISCO • RÉSEAUX</span>
                    <h3>Exploring Networking</h3>
                    <p>Compréhension fondamentale des réseaux informatiques, modèle OSI/TCP-IP, adressage IPv4/IPv6 et services d'infrastructure.</p>
                </div>
                <button class="btn" onclick="openCertModal('Exploring Networking', 'Validation des fondamentaux des réseaux informatiques, des protocoles de communication et de l’adressage IP.', 'Exploring.pdf')">Consulter</button>
            </div>

            <div class="item-card">
                <div>
                    <span class="badge">CISCO • SIMULATION</span>
                    <h3>Introduction to Packet Tracer</h3>
                    <p>Prise en main de l'environnement de simulation réseau Cisco et interconnexion d'équipements terminaux et intermédiaires.</p>
                </div>
                <button class="btn" onclick="openCertModal('Introduction to Packet Tracer', 'Certification d’introduction aux outils de simulation réseau et configuration de base des équipements Cisco.', 'Introduction_to_Packet_Tracer.pdf')">Consulter</button>
            </div>
        </div>
    </section>

    <!-- PROJETS -->
    <section id="projets" class="page card">
        <h2>🚀 Réalisations Professionnelles</h2>
        <div class="grid-2">
            <div class="item-card">
                <div>
                    <span class="badge">DÉVELOPPEMENT WEB</span>
                    <h3>🌐 Projet Billys 140</h3>
                    <p>Conception et intégration d'un site web vitrine responsive pour l'enseigne Billys 140. Travail sur l'ergonomie, le design moderne et l'interactivité client.</p>
                    <p style="font-size: 0.82rem; color: var(--accent-cyan);"><strong>Technologies :</strong> HTML5, CSS3, JavaScript</p>
                </div>
                <button class="btn" onclick="openCertModal('Projet Billys 140', 'Réalisation complète d’une interface web responsive avec structuration sémantique HTML5, mise en page Flexbox/Grid en CSS3 et interactions dynamiques en JavaScript.', null)">Détails du projet</button>
            </div>

            <div class="item-card">
                <div>
                    <span class="badge">INFRASTRUCTURE SISR</span>
                    <h3>💻 Labo Infrastructure Entreprise</h3>
                    <p>Déploiement complet d'un environnement virtualisé sous Proxmox simulant un réseau d'entreprise sécurisé : contrôleur de domaine, services réseaux et supervision.</p>
                    <p style="font-size: 0.82rem; color: var(--accent-cyan);"><strong>Technologies :</strong> Proxmox, Debian, Windows Server (AD/GPO), PfSense, GLPI</p>
                </div>
                <button class="btn" onclick="openCertModal('Labo Infrastructure SISR', 'Architecture virtualisée comprenant un pare-feu PfSense, un serveur Windows Server (Active Directory, DNS, DHCP, GPO), un serveur Linux Debian (MariaDB, NextCloud) et une supervision des services.', null)">Détails techniques</button>
            </div>
        </div>
    </section>

    <!-- VEILLE TECHNOLOGIQUE -->
    <section id="veille" class="page card">
        <h2>💡 Veille Technologique</h2>
        <p style="color: var(--text-muted); margin-bottom: 20px;">Sujet d'actualité simple et compréhensible par tous :</p>
        
        <div class="veille-box">
            <span class="badge">SÉCURITÉ AU QUOTIDIEN • AUTHENTIFICATION</span>
            <h3>La généralisation des Clés d'accès (Passkeys) sans mot de passe</h3>
            <p>
                Tout le monde utilise des mots de passe au quotidien. Pourtant, ils restent la cible numéro un des pirates (hameçonnage, fuites de données, mots de passe trop faibles).
            </p>
            <p>
                Pour régler ce problème, les géants du numérique déploient les <strong>Passkeys</strong>. Le principe est simple : au lieu de retenir un mot de passe, vous vous connectez en déverrouillant votre smartphone ou votre ordinateur grâce à votre <strong>empreinte digitale, votre visage (Face ID) ou votre code PIN</strong>.
            </p>
            <p>
                <strong>Pourquoi c'est révolutionnaire ?</strong> La clé secrète ne quitte jamais votre appareil personnel. Même si vous visitez un site frauduleux par erreur (phishing), aucun mot de passe ne peut être volé car il n'en existe tout simplement pas !
            </p>
            <p style="font-size: 0.82rem; color: var(--accent-cyan); font-family: 'JetBrains Mono', monospace; margin-bottom: 0;">
                Sources suivies : ANSSI (Cybermalveillance.gouv.fr), FIDO Alliance • Mise à jour : 2026
            </p>
        </div>
    </section>

    <!-- TABLEAU DE SYNTHÈSE -->
    <section id="synt" class="page card">
        <h2>📊 Tableau de Synthèse • Épreuve E4 (BTS SIO)</h2>
        <p style="color: var(--text-muted);">Consultez ci-dessous l'aperçu du tableau officiel de synthèse et téléchargez directement le fichier Excel officiel :</p>

        <div style="margin: 20px 0;">
            <button class="btn btn-pink" onclick="downloadTableauSynthese()">📥 Télécharger le Tableau de Synthèse (.xlsx)</button>
        </div>

        <div class="table-responsive">
            <table class="synthese-table">
                <thead>
                    <tr>
                        <th>Réalisations Professionnelles</th>
                        <th>Gérer le patrimoine informatique</th>
                        <th>Répondre aux incidents & demandes</th>
                        <th>Développer la présence en ligne</th>
                        <th>Travailler en mode projet</th>
                        <th>Mettre à disposition un service</th>
                        <th>Organiser son développement pro</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td><strong>Mise en place d'une infrastructure virtualisée (Proxmox / AD / Linux)</strong></td>
                        <td class="check-mark">✔</td>
                        <td class="check-mark">✔</td>
                        <td style="text-align:center;">—</td>
                        <td class="check-mark">✔</td>
                        <td class="check-mark">✔</td>
                        <td style="text-align:center;">—</td>
                    </tr>
                    <tr>
                        <td><strong>Déploiement GLPI (Gestion de parc et suivi des incidents)</strong></td>
                        <td class="check-mark">✔</td>
                        <td class="check-mark">✔</td>
                        <td style="text-align:center;">—</td>
                        <td style="text-align:center;">—</td>
                        <td class="check-mark">✔</td>
                        <td style="text-align:center;">—</td>
                    </tr>
                    <tr>
                        <td><strong>Création du site web Billys 140 & E-Portfolio SISR</strong></td>
                        <td style="text-align:center;">—</td>
                        <td style="text-align:center;">—</td>
                        <td class="check-mark">✔</td>
                        <td class="check-mark">✔</td>
                        <td class="check-mark">✔</td>
                        <td class="check-mark">✔</td>
                    </tr>
                    <tr>
                        <td><strong>Sécurisation réseau (PfSense, VLAN, Snort/Suricata, Chiffrement)</strong></td>
                        <td class="check-mark">✔</td>
                        <td style="text-align:center;">—</td>
                        <td style="text-align:center;">—</td>
                        <td class="check-mark">✔</td>
                        <td class="check-mark">✔</td>
                        <td style="text-align:center;">—</td>
                    </tr>
                    <tr>
                        <td><strong>Veille technologique & Certifications (Cisco, ANSSI EBIOS)</strong></td>
                        <td style="text-align:center;">—</td>
                        <td style="text-align:center;">—</td>
                        <td style="text-align:center;">—</td>
                        <td style="text-align:center;">—</td>
                        <td style="text-align:center;">—</td>
                        <td class="check-mark">✔</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </section>

    <!-- CONTACT -->
    <section id="contact" class="page card">
        <h2>📧 Contact Professionnel</h2>
        <p style="color: var(--text-muted);">N'hésitez pas à me contacter pour toute opportunité de stage, d'alternance ou d'échange technique.</p>
        <button class="btn" id="contact-toggle-btn" onclick="showContact()">Afficher mes coordonnées</button>
        
        <div id="contact-info" style="display:none; margin-top:22px; background: rgba(9, 13, 22, 0.85); border-left: 4px solid var(--accent-cyan); padding: 20px; border-radius: 8px; font-family:'JetBrains Mono', monospace;">
            <p style="margin: 6px 0;"><strong>Nom :</strong> Mohamed Junior Diaby Takoue</p>
            <p style="margin: 6px 0;"><strong>Téléphone :</strong> 06-05-92-13-70</p>
            <p style="margin: 6px 0;"><strong>Email :</strong> mohamedjuniordiaby111@gmail.com</p>
        </div>
    </section>
</main>

<!-- MODALE INFORMATIONS -->
<div id="info-modal" class="modal-overlay" onclick="closeCertModal()">
    <div class="modal-content" onclick="event.stopPropagation()">
        <button class="modal-close" onclick="closeCertModal()">&times;</button>
        <span class="badge">FICHE JUSTIFICATIVE</span>
        <h3 id="modal-title" style="color: #fff; font-size: 1.3rem; margin-bottom: 12px;">Titre</h3>
        <p id="modal-desc" style="color: var(--text-muted); margin-bottom: 20px;">Description</p>
        <div id="modal-file-action"></div>
    </div>
</div>

<script>
    function showPage(id, element) {
        document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
        const targetPage = document.getElementById(id);
        if (targetPage) {
            targetPage.classList.add('active');
        }

        document.querySelectorAll('#nav-links a').forEach(a => a.classList.remove('active-link'));
        if (element) {
            element.classList.add('active-link');
        }
        window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function showContact() {
        const box = document.getElementById('contact-info');
        const button = document.getElementById('contact-toggle-btn');
        if (box.style.display === 'none' || box.style.display === '') {
            box.style.display = 'block';
            button.textContent = 'Masquer mes coordonnées';
        } else {
            box.style.display = 'none';
            button.textContent = 'Afficher mes coordonnées';
        }
    }

    function openCertModal(title, description, pdfFilename) {
        document.getElementById('modal-title').textContent = title;
        document.getElementById('modal-desc').textContent = description;
        const actionDiv = document.getElementById('modal-file-action');
        
        if (pdfFilename) {
            actionDiv.innerHTML = `
                <p style="font-size: 0.85rem; color: var(--accent-cyan); margin-bottom: 12px;">
                    📄 Fichier associé : <code>${pdfFilename}</code>
                </p>
                <a href="${pdfFilename}" target="_blank" rel="noopener noreferrer" class="btn">Ouvrir le document PDF</a>
            `;
        } else {
            actionDiv.innerHTML = `<button class="btn" onclick="closeCertModal()">Fermer</button>`;
        }
        
        document.getElementById('info-modal').classList.add('open');
    }

    function closeCertModal() {
        document.getElementById('info-modal').classList.remove('open');
    }

    // Téléchargement sécurisé et direct du tableau de synthèse Excel
    const tableauSyntheseBase64 = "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";

    function downloadTableauSynthese() {
        const binaryString = atob(tableauSyntheseBase64);
        const len = binaryString.length;
        const bytes = new Uint8Array(len);
        for (let i = 0; i < len; i++) {
            bytes[i] = binaryString.charCodeAt(i);
        }
        const blob = new Blob([bytes], { type: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet" });
        const link = document.createElement('a');
        link.href = window.URL.createObjectURL(blob);
        link.download = "Annexe-6-1-Tableau-Synthese-Epreuve-E4-BTS-SIO.xlsx";
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
    }

    document.addEventListener('DOMContentLoaded', function() {
        const homeLink = document.querySelector('nav a');
        if (homeLink) homeLink.classList.add('active-link');
    });
</script>

</body>
</html>
