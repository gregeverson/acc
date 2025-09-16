import os
import accapi
from dotenv import load_dotenv

# Load environment variables from a .env file
load_dotenv()

# --- 1. Set up authentication and ACC client ---
CLIENT_ID = os.getenv("AUTODESK_CLIENT_ID")
CLIENT_SECRET = os.getenv("AUTODESK_CLIENT_SECRET")
ACCOUNT_ID = os.getenv("AUTODESK_ACCOUNT_ID") # e.g., 'your-acc-account-id'

if not all([CLIENT_ID, CLIENT_SECRET, ACCOUNT_ID]):
    raise ValueError("Please set AUTODESK_CLIENT_ID, AUTODESK_CLIENT_SECRET, and AUTODESK_ACCOUNT_ID environment variables.")

# Create an authentication client for the 2-legged flow (account:write scope)
auth_client = accapi.Authentication(
    session={}, # Using a dictionary for simplicity
    client_id=CLIENT_ID,
    client_secret=CLIENT_SECRET
)

# Request the 2-legged token with the necessary scope
scopes = ["account:write"]
auth_client.request_2legged_token(scopes=scopes)

# Create an ACC client instance
acc = accapi.Acc(auth_client=auth_client, account_id=ACCOUNT_ID)

# --- 2. Update the company record ---
def update_company(company_id: str, new_name: str = None, new_trade: str = None):
    """
    Updates an existing company record in Autodesk Construction Cloud.

    Args:
        company_id (str): The ID of the company to update.
        new_name (str, optional): The new name for the company.
        new_trade (str, optional): The new trade for the company.
    """
    try:
        companies_api = acc.companies
        
        # Prepare the payload with the fields you want to update
        payload = {}
        if new_name:
            payload["name"] = new_name
        if new_trade:
            payload["trade"] = new_trade

        if not payload:
            print("No updates specified. Exiting.")
            return

        print(f"Updating company with ID: {company_id}")
        
        response = companies_api.patch_companies(
            company_id=company_id,
            data=payload
        )
        
        print("Company updated successfully.")
        print(f"Response: {response}")

    except Exception as e:
        print(f"Error updating company: {e}")

# --- 3. Example Usage ---
if __name__ == "__main__":
    # Replace with your specific company ID and update details
    company_id_to_update = "your_company_id_here"
    new_company_name = "New Company Name Inc."
    new_company_trade = "General Contractor"

    update_company(
        company_id=company_id_to_update,
        new_name=new_company_name,
        new_trade=new_company_trade
    )
