sudo -u elastalert2 bash -c 'set -a; . /etc/elastalert2/elastalert2.env; set +a; echo "user=$ES_USERNAME"; [ -n "$ES_PASSWORD" ] && echo "password: présent" || echo "password: ABSENT"'

sudo -u elastalert2 bash -c 'set -a; . /etc/elastalert2/elastalert2.env; set +a; exec /opt/elastalert2/venv/bin/python -m elastalert.elastalert --config /etc/elastalert2/config.yaml --verbose'



Voici une version courte qui leur propose des pistes :

---

Bonjour,

Est-il possible de créer une VM à partir d'un fichier OVA (AppDynamics Virtual Appliance), avec les ressources qui y sont définies ? Voici quelques pistes possibles :

1. Importer l'OVA directement dans vSphere (vCenter).
2. Importer l'OVA dans Aria comme gabarit ou comme élément de catalogue.
3. Convertir l'OVA en gabarit vSphere, puis le déployer par Aria.
4. Une autre méthode que vous utilisez déjà.

Laquelle de ces options est faisable chez vous ?

Merci,

Mustapha Karim Jalal
Architecte technologique
