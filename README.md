# ---
# title: Quick Food Ordering System
# description: An interactive Google Colab notebook for ordering food using ipywidgets.
# author: B.Kavya
# ---

import ipywidgets as widgets
from IPython.display import display, clear_output

# 1. Define the food menu data
MENU = {
    "Burgers": {"Classic Beef": 8.99, "Cheeseburger": 9.99, "Veggie Burger": 7.99},
    "Pizza": {"Pepperoni": 12.99, "Margherita": 10.99, "BBQ Chicken": 13.99},
    "Sides": {"French Fries": 3.99, "Onion Rings": 4.49, "Garlic Bread": 4.99},
    "Drinks": {"Cola": 1.99, "Iced Tea": 2.49, "Water": 1.49}
}

# 2. Initialize an empty shopping cart
cart = {}

# 3. Create UI Components
header = widgets.HTML("<h2>🍔 Quick Food Order System 🍕</h2><hr>")
category_dropdown = widgets.Dropdown(options=list(MENU.keys()), description="Category:")
item_dropdown = widgets.Dropdown(description="Item:")
quantity_slider = widgets.IntSlider(value=1, min=1, max=10, description="Quantity:")
add_button = widgets.Button(description="Add to Cart", button_style="success", icon="shopping-cart")
checkout_button = widgets.Button(description="Checkout", button_style="info", icon="check")
output_area = widgets.Output()

# 4. Define UI Logic and Event Handlers
def update_items(*args):
    """Updates the item dropdown based on the selected category."""
    category = category_dropdown.value
    item_dropdown.options = list(MENU[category].keys())

category_dropdown.observe(update_items, 'value')
update_items() # Run once to populate the initial list

def render_cart():
    """Helper function to display current cart contents and total price."""
    if not cart:
        print("Your cart is empty.")
        return
    
    print("--- Current Cart ---")
    total_cost = 0.0
    for item, details in cart.items():
        item_total = details['price'] * details['qty']
        total_cost += item_total
        print(f"• {item} x{details['qty']} - ${item_total:.2f}")
    print("--------------------")
    print(f"Total: ${total_cost:.2f}\n")

def add_to_cart(b):
    """Adds the selected item and quantity to the cart."""
    category = category_dropdown.value
    item = item_dropdown.value
    qty = quantity_slider.value
    price = MENU[category][item]
    
    with output_area:
        clear_output(wait=True)
        if item in cart:
            cart[item]['qty'] += qty
        else:
            cart[item] = {'price': price, 'qty': qty}
        
        print(f"✅ Added {qty}x {item} to your cart!\n")
        render_cart()

def checkout(b):
    """Finalizes the order and clears the cart."""
    with output_area:
        clear_output(wait=True)
        if not cart:
            print("❌ Cannot checkout. Your cart is empty.")
            return
            
        print("🎉 Order Placed Successfully!")
        render_cart()
        print("Thank you for ordering with us!")
        cart.clear() # Reset cart after checkout

# Connect buttons to their logic
add_button.on_click(add_to_cart)
checkout_button.on_click(checkout)

# 5. Display the UI
display(header)
ui_layout = widgets.VBox([
    category_dropdown, 
    item_dropdown, 
    quantity_slider, 
    widgets.HBox([add_button, checkout_button]), 
    output_area
])
display(ui_layout)
