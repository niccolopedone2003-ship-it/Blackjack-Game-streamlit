🃏 Streamlit Blackjack

A full single-player Blackjack game built with Python + Streamlit, featuring a polished casino-style UI, animated chips, graphical cards, bankroll tracking, side bets, history, and detailed session statistics.

🎮 Features

Full blackjack rules: Hit, Stand, Double Down, Split (with Ace restrictions)

Side bets:

Perfect Pairs (perfect / colored / mixed)

21+3 (straight flush, three of a kind, straight, flush)

Insurance when dealer shows an Ace

Even Money option for natural Blackjack

Dealer logic (stands on soft 17)

Graphical cards with face-down hole card

Animated casino-style chips for wins/losses/pushes

Bankroll management: deposit, add funds, cash out

Detailed hand history with outcomes, cards, net results

Session analytics:

Win/Loss/Push stats

ROI

Hands per minute

Side-bet breakdown

Emoji streak tracker (🟢🔴🟡)

🚀 How to Run Locally
pip install -r requirements.txt
streamlit run app.py


Ensure your main file is named app.py (or set it as entrypoint on Streamlit Cloud).

🌐 Deploy on Streamlit Cloud

Upload these files to your GitHub repository:

app.py
requirements.txt
README.md


Then deploy from:

👉 https://share.streamlit.io/

⚠️ Disclaimer

This Blackjack implementation is for entertainment only.
No real gambling, no real money.
