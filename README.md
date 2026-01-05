<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>GC.digital - Formation Marketing Digital</title>
  
  <!-- CSS intégré -->
  <style>
    body {
      font-family: 'Arial', sans-serif;
      margin: 0;
      padding: 0;
      background: #f5f5f5;
      color: #333;
    }

    header {
      background: #0d6efd;
      color: #fff;
      padding: 20px;
      text-align: center;
    }

    button {
      background: #ffc107;
      color: #000;
      padding: 10px 20px;
      border: none;
      font-weight: bold;
      border-radius: 5px;
      cursor: pointer;
      margin-top: 10px;
    }

    input {
      display: block;
      margin: 10px 0;
      padding: 10px;
      width: 100%;
      max-width: 300px;
      border-radius: 5px;
      border: 1px solid #ccc;
    }

    .hero, .login-section, .modules {
      max-width: 800px;
      margin: 50px auto;
      padding: 20px;
      background: #fff;
      border-radius: 10px;
      box-shadow: 0px 4px 10px rgba(0,0,0,0.1);
      text-align: center;
    }

    h1, h2, h3 {
      margin-bottom: 20px;
    }

    ol {
      text-align: left;
      margin-left: 20px;
    }

    footer {
      background: #333;
      color: #fff;
      text-align: center;
      padding: 20px;
      margin-top: 50px;
    }

    #paypal-button-container {
      margin-top: 20px;
    }
  </style>

  <!-- PayPal SDK -->
  <script src="https://www.paypal.com/sdk/js?client-id=ARR80Nh7tT0d3Cs7g-3nfNJOjPaucuOZX2ig58EwZU8QUamDrBI6Wb7qqv8K5nxQt67IWkbFnW8XENMa&currency=EUR"></script>
</head>
<body>

  <!-- Page d’accueil -->
  <div id="home" class="hero">
    <h1>GC.digital</h1>
    <h2>Formation Marketing Digital Simplifiée</h2>
    <p>La GC.digital est une formation faite pour les personnes qui se sentent un peu perdues et qui ne veulent pas investir un gros capital pour débuter dans le marketing digital. La formation est claire et simple à comprendre.</p>
    <button onclick="showLogin()">Commencer maintenant</button>
  </div>
  
  <!-- Page Login / paiement -->
  <div id="login" class="login-section" style="display:none;">
    <h2>Connexion / Inscription</h2>
    <input type="email" id="email" placeholder="Adresse e-mail" required>
    <input type="password" id="password" placeholder="Mot de passe" required>
    <button onclick="loginUser()">Se connecter / S’inscrire</button>
    
    <h3>Paiement pour accéder à la formation</h3>
    <div id="paypal-button-container"></div>
  </div>
  
  <!-- Page Modules -->
  <div id="modules" class="modules" style="display:none;">
    <h2>Vos 10 modules de formation</h2>
    <ol>
      <li>Module 1 - Introduction au marketing digital</li>
      <li>Module 2 - Les bases du dropshipping</li>
      <li>Module 3 - Email marketing efficace</li>
      <li>Module 4 - Publicité sur les réseaux sociaux</li>
      <li>Module 5 - Création de contenu viral</li>
      <li>Module 6 - Optimisation SEO</li>
      <li>Module 7 - Automatisation des ventes</li>
      <li>Module 8 - Analyse des performances</li>
      <li>Module 9 - Stratégies avancées</li>
      <li>Module 10 - Monétisation et scaling</li>
    </ol>
  </div>

  <footer>
    &copy; 2026 GC.digital - Tous droits réservés
  </footer>

  <!-- JS intégré -->
  <script>
    // Afficher page login
    function showLogin() {
      document.getElementById('home').style.display = 'none';
      document.getElementById('login').style.display = 'block';
    }

    // Connexion simple
    function loginUser() {
      const email = document.getElementById('email').value;
      const password = document.getElementById('password').value;
      if(email && password){
        alert("Connexion réussie pour : " + email + "\nVeuillez maintenant effectuer le paiement pour débloquer les modules.");
      } else {
        alert("Veuillez remplir votre adresse e-mail et mot de passe !");
      }
    }

    // PayPal Button
    paypal.Buttons({
      createOrder: function(data, actions) {
        return actions.order.create({
          purchase_units: [{
            amount: { value: '49.99' } // prix de la formation
          }]
        });
      },
      onApprove: function(data, actions) {
        return actions.order.capture().then(function(details) {
          alert('Paiement réussi ! Merci ' + details.payer.name.given_name + ' ! Vous avez maintenant accès à vos modules.');
          document.getElementById('login').style.display = 'none';
          document.getElementById('modules').style.display = 'block';
          // Ici tu peux ajouter l'envoi d'un email via ton backend ou Firebase si tu veux
        });
      }
    }).render('#paypal-button-container');
  </script>

</body>
</html>
