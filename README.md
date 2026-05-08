# Supermarché eCommerce

Ce projet est un site e-commerce de supermarché en HTML, CSS, JavaScript et PHP.

## Fonctionnalités

- Page produits
- Page panier
- Page paiement
- CRUD produits (admin)
- Liste des commandes
- Page de connexion
- Page d'inscription

## Installation

1. Copier le dossier dans votre serveur local (ex: `C:\wamp64\www\ecommerce` ou `C:\xampp\htdocs\ecommerce`).
2. Créer une base de données MySQL `supermarche`.
3. Importer le fichier `db.sql` dans MySQL.
4. Mettre à jour les informations de connexion dans `includes/config.php` si nécessaire.
5. Accéder à `http://localhost/ecommerce/index.php`.

## Utilisateur de test

- Email : `admin@supermarche.test`
- Mot de passe : `admin123`

## Architecture

- `index.php` : page d'accueil et liste des produits
- `product.php` : page produit
- `cart.php` : panier
- `checkout.php` : paiement / validation de commande
- `login.php` : connexion
- `register.php` : inscription
- `admin_products.php` : gestion CRUD des produits
- `product_form.php` : création / modification de produit
- `orders.php` : liste des commandes
- `includes/` : fonctions communes et configuration
- `assets/` : styles et scripts
