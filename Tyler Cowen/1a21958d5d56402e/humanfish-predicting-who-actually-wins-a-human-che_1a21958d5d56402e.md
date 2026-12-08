---
id: "1a21958d5d56402e"
subject: "HumanFish — Predicting Who Actually Wins a Human Chess Game"
from: "Marginal REVOLUTION <donotreply@wordpress.com>"
to: ""
date: 2026-11-26 19:33:01
labels: ["CATEGORY_PERSONAL", "INBOX", "Tyler Cowen"]
label_ids: ["CATEGORY_PERSONAL", "INBOX", "Label_2466199532210586699"]
---
The eval bar on a chess broadcast answers the wrong question. It tells you what happens if two 3600-Elo engines play perfectly with infinite time. What you actually want to know while watching humans play is: who is going to win from here, how likely is a draw, and why?
HumanFish is an open hybrid model trained on 550,001 tournament positions (91,720 human 2400–2900 games) combining Stockfish 19, Leela Chess Zero, a grandmaster move predictor (DSC-150M), and live tournament clocks. It outputs calibrated
White Win / Draw / Black Win
odds—and shows the concrete moves behind every disagreement right on the board.
I have long wanted such a thing, here is [the link](https://marginalrevolution.com?action=user_content_redirect&uuid=5149055118a6a64a9a79d6dffb9465fa0c8ca478b408194db3701d1849b9686e&blog_id=42693868&post_id=94277&user_id=262258391&subs_id=225460721&signature=32d6389403443b66c7bf33ffa93b1381&email_name=new-post&user_email=ishan.mail@gmail.com&encoded_url=aHR0cHM6Ly9odW1hbmZpc2gudmVyY2VsLmFwcC9tZXRob2RvbG9neQ=&email_id=44a7bfe6cdaf109100374502ca22cfb5). Built by the well-known [book reviewer Patrick Collison](https://marginalrevolution.com?action=user_content_redirect&uuid=dbea7a2dc6ffb1a9dc82cb075314a4d14d92403a2d69d8046d5b2bed4a3baf60&blog_id=42693868&post_id=94277&user_id=262258391&subs_id=225460721&signature=ffaba0f042983334e8d3c2c53b3e8abf&email_name=new-post&user_email=ishan.mail@gmail.com&encoded_url=aHR0cHM6Ly9jaGF0Z3B0LmNvbS9zL3RfNmIwODg4NTJkMDI4ODE5MWJlNDI0NGI4NjMyNjc3N2I&email_id=44a7bfe6cdaf109100374502ca22cfb5).