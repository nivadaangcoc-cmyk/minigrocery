# minigrocery
from datetime import datetime  GROCERIES = {     "Rice (1kg)": 50,     "Eggs (dozen)": 75,     "Milk (1L)": 60,     "Bread (loaf)": 40,     "Chicken (1kg)": 180 }   def display_items():     """Displays all available grocery items and their prices."""     print("\n=== Grocery Items ===")     for i, (item, price) in enumerate(GROCERIES.items()
