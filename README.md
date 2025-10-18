import tkinter as tk
from tkinter import messagebox
import json
import os

# ---------- File Handling ----------
FILE_NAME = "contacts.json"

def load_contacts():
    if os.path.exists(FILE_NAME):
        with open(FILE_NAME, "r") as f:
            return json.load(f)
    return []

def save_contacts():
    with open(FILE_NAME, "w") as f:
        json.dump(contacts, f, indent=4)

# ---------- Core Functions ----------
def update_listbox(filtered=None):
    listbox.delete(0, tk.END)
    display_list = filtered if filtered is not None else contacts
    for contact in display_list:
        listbox.insert(tk.END, f"{contact['name']} | {contact['phone']}")

def add_contact():
    name = name_entry.get().strip()
    phone = phone_entry.get().strip()
    email = email_entry.get().strip()
    address = address_entry.get().strip()

    if name == "" or phone == "":
        messagebox.showwarning("Input Error", "Name and Phone are required!")
        return

    contacts.append({"name": name, "phone": phone, "email": email, "address": address})
    save_contacts()
    update_listbox()
    clear_entries()
    messagebox.showinfo("Success", f"Contact '{name}' added successfully!")

def delete_contact():
    try:
        index = listbox.curselection()[0]
        contact = contacts.pop(index)
        save_contacts()
        update_listbox()
        messagebox.showinfo("Deleted", f"Contact '{contact['name']}' deleted!")
    except IndexError:
        messagebox.showwarning("Selection Error", "Please select a contact to delete!")

def update_contact():
    try:
        index = listbox.curselection()[0]
        contact = contacts[index]

        name = name_entry.get().strip()
        phone = phone_entry.get().strip()
        email = email_entry.get().strip()
        address = address_entry.get().strip()

        if name == "" or phone == "":
            messagebox.showwarning("Input Error", "Name and Phone are required!")
            return

        contacts[index] = {"name": name, "phone": phone, "email": email, "address": address}
        save_contacts()
        update_listbox()
        clear_entries()
        messagebox.showinfo("Updated", f"Contact '{name}' updated successfully!")
    except IndexError:
        messagebox.showwarning("Selection Error", "Please select a contact to update!")

def search_contact():
    query = search_entry.get().strip().lower()
    filtered = [c for c in contacts if query in c['name'].lower() or query in c['phone']]
    update_listbox(filtered)

def clear_entries():
    name_entry.delete(0, tk.END)
    phone_entry.delete(0, tk.END)
    email_entry.delete(0, tk.END)
    address_entry.delete(0, tk.END)
    search_entry.delete(0, tk.END)

# ---------- GUI Setup ----------
root = tk.Tk()
root.title("📇 Contact Management System")
root.geometry("600x500")
root.config(bg="#F3F4F6")

contacts = load_contacts()

# ---------- Labels and Entries ----------
tk.Label(root, text="Name *", bg="#F3F4F6").place(x=20, y=20)
name_entry = tk.Entry(root, width=30)
name_entry.place(x=120, y=20)

tk.Label(root, text="Phone *", bg="#F3F4F6").place(x=20, y=60)
phone_entry = tk.Entry(root, width=30)
phone_entry.place(x=120, y=60)

tk.Label(root, text="Email", bg="#F3F4F6").place(x=20, y=100)
email_entry = tk.Entry(root, width=30)
email_entry.place(x=120, y=100)

tk.Label(root, text="Address", bg="#F3F4F6").place(x=20, y=140)
address_entry = tk.Entry(root, width=30)
address_entry.place(x=120, y=140)

# ---------- Buttons ----------
tk.Button(root, text="Add Contact", width=15, bg="#4CAF50", fg="white", command=add_contact).place(x=400, y=20)
tk.Button(root, text="Update Contact", width=15, bg="#2196F3", fg="white", command=update_contact).place(x=400, y=60)
tk.Button(root, text="Delete Contact", width=15, bg="#f44336", fg="white", command=delete_contact).place(x=400, y=100)
tk.Button(root, text="Clear Fields", width=15, bg="#9E9E9E", fg="white", command=clear_entries).place(x=400, y=140)

# ---------- Search ----------
tk.Label(root, text="Search:", bg="#F3F4F6").place(x=20, y=200)
search_entry = tk.Entry(root, width=30)
search_entry.place(x=80, y=200)
tk.Button(root, text="Search", width=12, bg="#FF9800", fg="white", command=search_contact).place(x=400, y=195)

# ---------- Listbox ----------
listbox = tk.Listbox(root, width=70, height=12, bg="#E0E0E0")
listbox.place(x=20, y=250)

update_listbox()

root.mainloop()
