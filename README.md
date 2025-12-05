# Python-Pharmacy-Inventory-System
Python Pharmacy Inventory System
import tkinter as tk
from tkinter import messagebox

# Function to add medication to the list
def add_medication():
    name = name_entry.get()
    qty = qty_entry.get()
    price = price_entry.get()

    if name and qty.isdigit() and price.replace('.', '', 1).isdigit():
        item = f"{name} | Qty: {qty} | Price: ₹{price}"
        medication_list.insert(tk.END, item)
        name_entry.delete(0, tk.END)
        qty_entry.delete(0, tk.END)
        price_entry.delete(0, tk.END)
    else:
        messagebox.showwarning("Invalid Input", "Please enter valid name, quantity, and price.")

# Function to delete selected medication
def delete_medication():
    try:
        selected = medication_list.curselection()[0]
        medication_list.delete(selected)
    except IndexError:
        messagebox.showwarning("Selection Error", "Please select a medication to delete.")

# Main window
root = tk.Tk()
root.title("Pharmacy System")
root.geometry("400x500")
root.resizable(False, False)

# Heading
tk.Label(root, text="Pharmacy Inventory System", font=("Helvetica", 16, "bold")).pack(pady=10)

# Name Entry
tk.Label(root, text="Medication Name:").pack()
name_entry = tk.Entry(root)
name_entry.pack(pady=5)

# Quantity Entry
tk.Label(root, text="Quantity:").pack()
qty_entry = tk.Entry(root)
qty_entry.pack(pady=5)

# Price Entry
tk.Label(root, text="Price (₹):").pack()
price_entry = tk.Entry(root)
price_entry.pack(pady=5)

# Add Button
tk.Button(root, text="Add Medication", command=add_medication, bg="green", fg="white").pack(pady=10)

# Medication List
tk.Label(root, text="Inventory List:").pack()
medication_list = tk.Listbox(root, width=50, height=10)
medication_list.pack(pady=10)

# Delete Button
tk.Button(root, text="Delete Selected", command=delete_medication, bg="red", fg="white").pack(pady=5)

# Run main loop
root.mainloop()
