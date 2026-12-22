# Automated Billing Software

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.2.3-150458?logo=pandas&logoColor=white)
![License](https://img.shields.io/badge/License-Unlicense-blue)

A menu-driven billing program for the terminal. Admins manage staff and products, employees maintain the catalogue, and customers fill a cart and get a bill with tax and discount. Built as a first-year team project by CSE-C students, with pandas and CSV files as the data store.

## Key features

- **Three roles:** admin, employee and customer menus.
- **Product management:** admins add, update, delete and view products; employees add, update and view them.
- **Staff management:** admins can add employee accounts.
- **Shopping cart:** customers add products by item number and review the cart.
- **Billing:** 18% tax, and a 10% discount when the cart total is above ₹1000.

## Tech stack

Python, pandas, and CSV files. It needs Python 3.12 or newer because of the f-string syntax used in `support.py`; it was written on 3.13.3.

## Project structure

```text
├── main_code.py     # menus and program flow for each role
├── support.py       # reads and writes the CSV files, checks logins
├── database.csv     # products (item_name, price)
├── admin.csv        # admin accounts
└── employee.csv     # employee accounts
```

## Quick start

```bash
git clone https://github.com/mrlucifer006/Automated-billing-software-backend.git
cd Automated-billing-software-backend
pip install pandas==2.2.3
python main_code.py
```

Choose Admin, Employee or Customer and follow the prompts. The program clears the screen with the Windows `cls` command; on Linux and macOS it still runs, but the screen isn't cleared.

## Known limitations

- Logins are stored as plain text, so use sample credentials only.
- The login check stops at the first row, so only the first admin and the first employee account can sign in.
- New products are numbered by row count, which can overwrite an existing item if the numbering in `database.csv` has gaps.
- There are no automated tests.

## Contributing

Issues and pull requests are welcome.

## License

Released into the public domain under [the Unlicense](LICENSE).
