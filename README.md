# cit_fondamentaux_python-
import csv

class Membre:
    """Représente un membre de la coopérative maraîchère de Kindia."""
    def __init__(self, nom, village, surface_ha, cotisations=None):
        self.nom = nom
        self.village = village
        self.surface_ha = float(surface_ha)
        # Si on ne donne pas de liste, on part d'une liste vide
        self.cotisations = list(cotisations) if cotisations is not None else []

    def cotiser(self, montant):
        """Ajoute une cotisation. Refuse les montants négatifs ou nuls."""
        if montant <= 0:
            print(f"Cotisation refusée pour {self.nom} : {montant} (doit être > 0)")
            return False
        self.cotisations.append(montant)
        return True

    def total_cotise(self):
        """Retourne la somme des cotisations."""
        return sum(self.cotisations)

    def __str__(self):
        return f"{self.nom} - {self.village} - {self.surface_ha} ha - Total cotisé : {self.total_cotise()} GNF"

class MembreBureau(Membre):
    """Membre du bureau : hérite de Membre et ajoute une fonction."""
    def __init__(self, nom, village, surface_ha, fonction, cotisations=None):
        super().__init__(nom, village, surface_ha, cotisations)
        self.fonction = fonction

    def __str__(self):
        return f"{self.nom} - {self.village} - {self.surface_ha} ha - {self.fonction} - Total cotisé : {self.total_cotise()} GNF"

def sauvegarder_csv(membres, chemin):
    """Exporte nom, village, surface_ha et total cotisé dans un fichier CSV."""
    with open(chemin, "w", newline="", encoding="utf-8") as f:
        writer = csv.writer(f)
        writer.writerow(["nom", "village", "surface_ha", "total_cotise"])
        for m in membres:
            writer.writerow([m.nom, m.village, m.surface_ha, m.total_cotise()])
    print(f"Sauvegarde réussie dans {chemin}")

def charger_csv(chemin):
    """Relit le CSV et affiche chaque ligne avec conversion des types numériques."""
    with open(chemin, "r", encoding="utf-8") as f:
        reader = csv.DictReader(f)
        for ligne in reader:
            nom = ligne["nom"]
            village = ligne["village"]
            surface_ha = float(ligne["surface_ha"])
            total_cotise = float(ligne["total_cotise"])
            print(f"{nom} | {village} | {surface_ha} ha | Total : {total_cotise} GNF")

# 3. Création de 4 membres (dont 1 du bureau)
membres = [
    Membre("Fatoumata Camara", "Kindia Centre", 1.5),
    Membre("Moussa Diallo", "Frifia", 2.0),
    Membre("Aminata Soumah", "Manque-pas", 0.8),
    MembreBureau("Ibrahima Keita", "Kindia Centre", 1.2, "trésorier"),
]

# Enregistrement des cotisations variées
membres[0].cotiser(50000)
membres[0].cotiser(25000)
membres[1].cotiser(100000)
membres[2].cotiser(15000)
membres[3].cotiser(75000)
membres[3].cotiser(50000)
membres[0].cotiser(-1000)  # test : doit être refusé
membres[1].cotiser(0)      # test : doit être refusé

for m in membres:
    print(m)

sauvegarder_csv(membres, "membres_kindia.csv")
print("--- Relecture du CSV ---")
charger_csv("membres_kindia.csv")
