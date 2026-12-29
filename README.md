Delivery Service Fee Calculator



Description:



The Delivery Service Fee Calculator is a Python application that calculates delivery charges based on delivery type and the number of parcels.



Delivery Rates



| Delivery Type | Price Per Parcel |

| Standard      | Rs. 100          |

| Priority      | Rs. 150          |

| Express       | Rs. 200          |



Fee Calculation:



The project uses the `calculate\_fee()` function defined in `fee.py`.





def calculate\_fee(kind: str, quantity: int) -> int:

&#x20;   if quantity < 1:

&#x20;       raise ValueError("Parcel quantity must be at least 1")



&#x20;   try:

&#x20;       rate = RATES\[kind]

&#x20;   except KeyError:

&#x20;       raise ValueError(f"Unknown delivery type: {kind}") from None



&#x20;   return rate \* quantity





Features:

\- Calculates standard delivery charges.

\- Calculates priority delivery charges.

\- Calculates express delivery charges.

\- Validates parcel quantity.

\- Handle unknown delivery types using ValueError.

\- Uses a dictionary-based pricing structure.

\- Includes automated unit tests using Python unittest.



Example Usage:



from fee import calculate\_fee



print(calculate\_fee("standard", 2))

print(calculate\_fee("priority", 3))

print(calculate\_fee("express", 2))



output:



200

450

400





Running Unit Tests:



python -m unittest discover -v





Tools Used



\- Python

\- Git and Git Bash

\- GitHub

\- Flask

\- unittest

\- GitHub Actions

