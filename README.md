# texte.py
texte = input("Entrez un mot ou une phrase : ")

longueur = len(texte)
maj = texte.upper()
min_texte = texte.lower()
inverse = texte[::-1]

nettoye = "".join(ch.lower() for ch in texte if ch.isalnum())
est_palindrome = nettoye == nettoye[::-1]

print(f"Longueur : {longueur}")
print(f"Majuscules : {maj}")
print(f"Minuscules : {min_texte}")
print(f"Inversion : {inverse}")
print(f"Palindrome : {est_palindrome}")

# Différence modification sur place (réaffectation) vs conservation de l'originale
originale = texte
texte = texte.strip()
print(f"Originale : {originale!r} | Réaffectée : {texte!r}")
```[span_0](start_span)[span_0](end_span)
