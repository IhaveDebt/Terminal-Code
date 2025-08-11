import os,
import random,
import string,
import requests,
import speedtest,
from datetime import datetime,

# --- Internet Speed Test ---
def internet_speed_test():
    st = speedtest.Speedtest()
    st.get_best_server()
    download = st.download() / 1_000_000
    upload = st.upload() / 1_000_000
    print(f"Download Speed: {download:.2f} Mbps")
    print(f"Upload Speed: {upload:.2f} Mbps")

# --- Password Generator ---
def generate_password(length=12):
    characters = string.ascii_letters + string.digits + "!@#$%^&*()"
    password = ''.join(random.choice(characters) for _ in range(length))
    print(f"Generated Password: {password}")

# --- Currency Converter ---
def currency_converter(amount, from_currency, to_currency):
    try:
        url = f"https://api.exchangerate-api.com/v4/latest/{from_currency.upper()}"
        response = requests.get(url).json()
        rate = response['rates'][to_currency.upper()]
        converted_amount = amount * rate
        print(f"{amount} {from_currency.upper()} = {converted_amount:.2f} {to_currency.upper()}")
    except:
        print("Error fetching exchange rates.")

# --- File Cleaner ---
def clean_folder(folder_path, days_old=30):
    now = datetime.now().timestamp()
    for filename in os.listdir(folder_path):
        file_path = os.path.join(folder_path, filename)
        if os.path.isfile(file_path):
            file_age = now - os.path.getmtime(file_path)
            if file_age > days_old * 86400:
                os.remove(file_path)
                print(f"Deleted: {filename}")

# --- Menu ---
def main():
    while True:
        print("\n--- Multi Tool ---")
        print("1. Internet Speed Test")
        print("2. Generate Password")
        print("3. Currency Converter")
        print("4. Clean Folder")
        print("5. Exit")
        
        choice = input("Choose an option: ")
        
        if choice == "1":
            internet_speed_test()
        elif choice == "2":
            length = int(input("Password length: "))
            generate_password(length)
        elif choice == "3":
            amount = float(input("Amount: "))
            from_curr = input("From currency (e.g., USD): ")
            to_curr = input("To currency (e.g., EUR): ")
            currency_converter(amount, from_curr, to_curr)
        elif choice == "4":
            path = input("Folder path: ")
            days = int(input("Delete files older than X days: "))
            clean_folder(path, days)
        elif choice == "5":
            print("Goodbye!")
            break
        else:
            print("Invalid choice. Try again.")

if __name__ == "__main__":
    main()
