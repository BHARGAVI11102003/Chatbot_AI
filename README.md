#knowledge_base.json#
{
  "general_info": {
    "app's purpose": "Our platform connects investors and borrowers for Islamic-compliant financing.",
    "working of the app": "Borrowers apply for financing, and investors fund them. Returns are shared based on Murabaha principles.",
    "platform_security":"Our platform uses secure encryption and follows data protection laws to keep your information safe.",
    "customer_support":"You can contact our support team via email at support@example.com or call 123-456-7890.",
    "Information_required":"The following informations are required to apply for loan:Person's name,email,contact number,ID Proof number(any thing like aadhaar,PAN,DL...etc),Passport photo,bank account no.",
    "languages_supported": "Our platform supports English, Hindi,Tamil and Arabic. More languages will be added soon.",
    "mobile_devices_supported": "You can use our services via our mobile app, available on iOS and Android.",
    "fees_and_charges": "We do not charge registration fees. Small transaction fees may apply during investments or withdrawals.",
    "registration": "Click 'Sign Up' on our website, fill in the form, and verify your email.",
    "mode_of_contact": "You can reach us via live chat on our website, email support@example.com, or call our hotline."

  },
  "investor": {
    "how_to_invest": "Go to the 'Invest' section and choose an opportunity.",
    "minimum_amount": "The minimum investment amount is ₹5,000.",
    "investment_return": "You can track returns in your dashboard under 'My Investments'.",
    "investment_risks":"All investments carry some risk. Please review our risk disclosures before investing.",
    "withdrawal_process":"You can request withdrawal of your investment returns via the dashboard. Withdrawals are processed within 5 business days.",
    "investment_duration":"Investment durations vary depending on the opportunity. Typical terms range from 6 to 24 months.",
    "early_withdrawal": "Early withdrawal is allowed in certain cases but may reduce your returns.",
    "tax_information": "Investment returns may be subject to local tax laws. Please consult your tax advisor.",
    "risk_management": "We perform due diligence on all borrowers to minimize investor risk.",
    "tracking_investment": "You can track your investments through the 'My Portfolio' section in your dashboard."

  },
  "borrower": {
    "how_to_apply_for_loan": "Register and submit the loan application with required documents.",
    "required_documents_for_financing": "You need ID proof, income proof, and bank statements.",
    "loan_eligibility":"To be eligible, you must be a resident, have a steady income, and pass our credit checks.",
    "loan_interest_rate":"Our loans comply with Islamic financing principles, so there is no interest charged.",
    "loan_status_tracking":"You can track your loan application status in your account dashboard.",
    "loan_processing_time": "Loan applications are processed within 3-5 business days.",
    "loan_repayment_methods": "You can repay using bank transfer, UPI, or our partner payment gateways.",
    "loan_extension": "You can request an extension by contacting support before your due date."
  },
  "tracking": {
    "repayment_due": "Repayments are due monthly. Check your dashboard for exact dates.",
    "late_payment":"Late payments may incur penalties as per your agreement. Please check your dashboard for details.",
    "account_statement":"You can track your loan application status in your account dashboard.",
    "how_to_download_statement": "Go to your account dashboard, select 'Statements', and click 'Download PDF'.",
    "due_date_reminder": "We send SMS and email reminders 3 days before your repayment is due."
  },
  "FAQ": {
    "what_is_murabaha": "Murabaha is a Shariah-compliant contract where profit is pre-agreed.",
    "missing_repayments": "Missing repayments may lead to penalties or suspension of account.",
    "how_to_reset_password":"To reset your password, click on 'Forgot Password' on the login page and follow the instructions.",
    "account_closure":"To close your account, please contact customer support with your request.",
    "privacy_policy":"You can read our privacy policy on the website under 'Legal' section.",
    "how_to_update_profile": "You can update your profile by logging into your account and selecting 'Profile Settings'.",
    "is_platform_shariah_certified": "Yes, our platform is certified by recognized Shariah scholars.",
    "how_to_change_bank_account": "Please contact support with your new bank account details for verification."

  }
}

#code#
from fastapi import FastAPI
from pydantic import BaseModel
from typing import Optional
import json

app=FastAPI()

with open("knowledge_base.json") as f:
    kb=json.load(f)

user_context={}

class ChatRequest(BaseModel):
    message:str
    session_id:Optional[str]=None

def class_intert(message:str):
    msg=message.lower()
    print(f"Classifying intent for message: '{msg}'")  # Debug line
    if any(word in msg for word in ["invest","investment","investor","minimum_amount","withdrawal","duration","tax","management"]):
        print("Intent: investor_queries")
        return "investor"
    elif any(word in msg for word in ["borrower","borrow","financing","loan","time","repayment","extension"]):
        print("Intent: borrower_queries")
        return "borrower"
    elif any(word in msg for word in ["repayment","due","statement","date"]):
        print("Intent: finance_tracking")
        return "tracking"
    elif any(word in msg for word in ["murabaha","missing","password","policy","closure","account","shariah","profile"]):
        print("Intent: FAQs")
        return "FAQ"
    else:
        print("Intent: general_info")
        return "general_info"


def get_response(intent, message):
    # Simple exact or close match lookup inside intent category
    intent_kb = kb.get(intent, {})
    # Find closest question match
    from difflib import get_close_matches

    keys = list(intent_kb.keys())
    match = get_close_matches(message.lower(), keys, n=1, cutoff=0.5)
    if match:
        return intent_kb[match[0]]
    else:
        return None

@app.post("/chat")
async def chat_endpoint(chat_req:ChatRequest):
    session = chat_req.session_id or "default"
    user_msg = chat_req.message

    # Get previous context (not fully implemented, placeholder)
    context = user_context.get(session,[])

    intent = class_intert(user_msg)
    response = get_response(intent, user_msg)

    if not response:
        # fallback response
        response = "Sorry, I couldn't understand your question. Could you please rephrase?"

    # Update context (store last 3-5 messages)
    context.append({"user": user_msg, "bot": response})
    user_context[session] = context[-5:]

    return {"response": response}


#sample outputs:#
1){
	message:"how the app works?"
	session_id:"string" (takes as "default" if no id is given since its optional to give it)
}

response:
{
    Borrowers apply for financing, and investors fund them. Returns are shared based on Murabaha principles.
}

2)
{

    "message":"which mobile devices does the app supports?"
}

response:
{
     You can use our services via our mobile app, available on iOS and Android.
}

3)
{
   "message":how to contact us?
}


{
  "response": "You can reach us via live chat on our website, email support@example.com, or call our hotline."
}

4)
{
  "message": "how the registration process is did?",
  "session_id": "string"
}

{
  "response": "Click 'Sign Up' on our website, fill in the form, and verify your email."
}

5)
{
  "message": "which kind of languages are supported by this app?",
  "session_id": "string"
}

{
  "response": "Our platform supports English, Hindi,Tamil and Arabic. More languages will be added soon."
}

6)
{
  "message": "how much fees and charges does it cost?",
  "session_id": "string"
}

{
  "response": "We do not charge registration fees. Small transaction fees may apply during investments or withdrawals."
}

7)
{
  "message": "is there any early withdrawal?",
  "session_id": "string"
}

{
  "response": "Early withdrawal is allowed in certain cases but may reduce your returns."
}

8)
{
  "message": "is early withdrawal allowed?",
  "session_id": "string"
}

{
  "response": "Early withdrawal is allowed in certain cases but may reduce your returns."
}

9)
{
  "message": "how the customer support is handled?",
  "session_id": "string"
}

{
  "response": "You can contact our support team via email at support@example.com or call 123-456-7890."
}

10)
{
  "message": "give me the information required for this app.",
  "session_id": "string"
}

{
  "response": "The following informations are required to apply for loan:Person's name,email,contact number,ID Proof number(any thing like aadhaar,PAN,DL...etc),Passport photo,bank account no."
}


11)
{
  "message": "what about investment,investment returns?",
  "session_id": "string"
}

{
  "response": "You can track returns in your dashboard under 'My Investments'."
}

12)
{
  "message": "how to invest?",
  "session_id": "string"
}

{
  "response": "Go to the 'Invest' section and choose an opportunity."
}

13)
{
  "message": "tell me about investment risks.",
  "session_id": "string"
}

{
  "response": "All investments carry some risk. Please review our risk disclosures before investing."
}

14)
{
  "message": "how to track investments?",
  "session_id": "string"
}

{
  "response": "You can track your investments through the 'My Portfolio' section in your dashboard."
}

15)
{
  "message": "Can you tell me about the investment duration?",
  "session_id": "string"
}

{
  "response": "Investment durations vary depending on the opportunity. Typical terms range from 6 to 24 months."
}

16)
{
  "message": "explain about the risk management.",
  "session_id": "string"
}

{
  "response": "We perform due diligence on all borrowers to minimize investor risk."
}

17)
{
  "message": "how to check information for tax?",
  "session_id": "string"
}

{
  "response": "Investment returns may be subject to local tax laws. Please consult your tax advisor."
}

18)
{
  "message": "How much amount i can invest?",
  "session_id": "string"
}

{
  "response": "Investment returns may be subject to local tax laws. Please consult your tax advisor."
}

19)
{
  "message": "what is the minimum investment amount?",
  "session_id": "string"
}

{
  "response": "The minimum investment amount is â‚¹5,000."
}

20)
{
  "message": "how to manage investment risks?",
  "session_id": "string"
}

{
  "response": "All investments carry some risk. Please review our risk disclosures before investing."
}

21)
{
  "message": "how to apply for loan?",
  "session_id": "string"
}

{
  "response": "Register and submit the loan application with required documents."
}

22)
{
  "message": "which documents are needed for financing?",
  "session_id": "string"
}

{
  "response": "You need ID proof, income proof, and bank statements."
}

23)
{
  "message": "give me the criteria for loan eligibility.",
  "session_id": "string"
}

{
  "response": "To be eligible, you must be a resident, have a steady income, and pass our credit checks."
}

24)
{
  "message": "give me about loan status tracking.",
  "session_id": "string"
}

{
  "response": "You can track your loan application status in your account dashboard."
}

25)
{
  "message": "how do we handle loan interest rate?",
  "session_id": "string"
}

{
  "response": "Our loans comply with Islamic financing principles, so there is no interest charged."
}

26)
{
  "message": "what are the repayment methods in loan?",
  "session_id": "string"
}

{
  "response": "You can repay using bank transfer, UPI, or our partner payment gateways."
}

27)
{
  "message": "give me the loan processing time period.",
  "session_id": "string"
}

{
  "response": "Loan applications are processed within 3-5 business days."
}

28)
{
  "message": "is there any loan extension given?",
  "session_id": "string"
}

{
  "response": "You can request an extension by contacting support before your due date."
}


29)
{
  "message": "how to track account statement?",
  "session_id": "string"
}

{
  "response": "You can track your loan application status in your account dashboard."
}

30)
{
  "message": "how to download account statement?",
  "session_id": "string"
}

{
  "response": "Go to your account dashboard, select 'Statements', and click 'Download PDF'."
}

31)
{
  "message": "how will you send reminder when the payment is nearing due date?",
  "session_id": "string"
}

{
  "response": "Sorry, I couldn't understand your question. Could you please rephrase?"
}


32)
{
  "message": "how will you send due date reminder?",
  "session_id": "string"
}

{
  "response": "We send SMS and email reminders 3 days before your repayment is due."
}

33)
{
  "message": "what is murabaha?",
  "session_id": "string"
}

{
  "response": "Murabaha is a Shariah-compliant contract where profit is pre-agreed."
}

34)
{
  "message": "how to reset password in app?",
  "session_id": "string"
}

{
  "response": "To reset your password, click on 'Forgot Password' on the login page and follow the instructions."
}

35)
{
  "message": "how to close my bank account in this app?",
  "session_id": "string"
}

{
  "response": "Please contact support with your new bank account details for verification."
}

36)
{
  "message": "how to check privacy policy?",
  "session_id": "string"
}

{
  "response": "You can read our privacy policy on the website under 'Legal' section."
}

37)
{
  "message": "is platform shariah a verified platform?",
  "session_id": "string"
}

{
  "response": "Yes, our platform is certified by recognized Shariah scholars."
}






