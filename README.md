<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Restaurant Menu</title>
  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      margin: 0;
      padding: 0;
      background-color: #fdfdfd;
      color: #333;
    }

    header {
      background-color: #c0392b;
      color: white;
      text-align: center;
      padding: 20px 10px;
    }

    header h1 {
      margin: 0;
      font-size: 28px;
    }

    .menu-container {
      max-width: 900px;
      margin: 30px auto;
      padding: 0 20px;
    }

    .menu-category {
      margin-bottom: 40px;
    }

    .menu-category h2 {
      border-bottom: 2px solid #c0392b;
      padding-bottom: 5px;
      margin-bottom: 20px;
      font-size: 24px;
    }

    .menu-item {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      margin-bottom: 20px;
      border-bottom: 1px dashed #ccc;
      padding-bottom: 10px;
    }

    .menu-item img {
      width: 80px;
      height: 80px;
      object-fit: cover;
      border-radius: 6px;
      margin-right: 15px;
    }

    .menu-item-info {
      flex: 1;
    }

    .menu-item-info h3 {
      margin: 0;
      font-size: 18px;
    }

    .menu-item-info p {
      margin: 5px 0 0;
      font-size: 14px;
      color: #777;
    }

    .menu-price {
      font-weight: bold;
      color: #2c3e50;
      white-space: nowrap;
    }

    @media (max-width: 600px) {
      .menu-item {
        flex-direction: column;
        align-items: flex-start;
      }

      .menu-item img {
        margin-bottom: 10px;
      }

      .menu-price {
        margin-top: 8px;
      }
    }
  </style>
</head>
<body>

  <header>
    <h1>Gusto Italiano - Menu</h1>
  </header>

  <div class="menu-container">

    <!-- Starters -->
    <div class="menu-category">
      <h2>Starters</h2>

      <div class="menu-item">
        <img src="https://via.placeholder.com/80" alt="Bruschetta">
        <div class="menu-item-info">
          <h3>Bruschetta</h3>
          <p>Grilled bread with tomatoes, garlic, basil, and olive oil.</p>
        </div>
        <div class="menu-price">$6.00</div>
      </div>

      <div class="menu-item">
        <img src="https://via.placeholder.com/80" alt="Garlic Bread">
        <div class="menu-item-info">
          <h3>Garlic Bread</h3>
          <p>Toasted baguette with garlic butter and herbs.</p>
        </div>
        <div class="menu-price">$4.50</div>
      </div>
    </div>

    <!-- Main Courses -->
    <div class="menu-category">
      <h2>Main Courses</h2>

      <div class="menu-item">
        <img src="https://via.placeholder.com/80" alt="Spaghetti Carbonara">
        <div class="menu-item-info">
          <h3>Spaghetti Carbonara</h3>
          <p>Classic Roman pasta with egg, cheese, pancetta, and pepper.</p>
        </div>
        <div class="menu-price">$12.00</div>
      </div>

      <div class="menu-item">
        <img src="https://via.placeholder.com/80" alt="Margherita Pizza">
        <div class="menu-item-info">
          <h3>Margherita Pizza</h3>
          <p>Fresh mozzarella, tomatoes, basil, and olive oil.</p>
        </div>
        <div class="menu-price">$10.00</div>
      </div>
    </div>

    <!-- Desserts -->
    <div class="menu-category">
      <h2>Desserts</h2>

      <div class="menu-item">
        <img src="https://via.placeholder.com/80" alt="Tiramisu">
        <div class="menu-item-info">
          <h3>Tiramisu</h3>
          <p>Layered Italian dessert with mascarpone and coffee-soaked ladyfingers.</p>
        </div>
        <div class="menu-price">$5.50</div>
      </div>

      <div class="menu-item">
        <img src="https://via.placeholder.com/80" alt="Panna Cotta">
        <div class="menu-item-info">
          <h3>Panna Cotta</h3>
          <p>Chilled cream dessert with berry sauce.</p>
        </div>
        <div class="menu-price">$5.00</div>
      </div>
    </div>

    <!-- Beverages -->
    <div class="menu-category">
      <h2>Beverages</h2>

      <div class="menu-item">
        <img src="https://via.placeholder.com/80" alt="Espresso">
        <div class="menu-item-info">
          <h3>Espresso</h3>
          <p>Rich Italian-style coffee shot.</p>
        </div>
        <div class="menu-price">$2.50</div>
      </div>

      <div class="menu-item">
        <img src="https://via.placeholder.com/80" alt="Sparkling Water">
        <div class="menu-item-info">
          <h3>Sparkling Water</h3>
          <p>Chilled carbonated mineral water.</p>
        </div>
        <div class="menu-price">$1.50</div>
      </div>
    </div>

  </div>

</body>
</html>
