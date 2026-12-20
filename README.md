VIGTIGT, efter du har unzippet så omdøb navnet på mappen til Fysik22.7 ellers kan den ikke finde mappen i terminalen.
# Fysik_Calc
En lommeregner til kurset 10060. Du giver den de variable du har tilgængelig og den leder igennem formelsamlingen. Til nogle af mere interaktive opgaver kan den også assistere.
# cd "$HOME/Downloads" && unzip -nq Fysik24.zip && bash Fysik24/start.sh 

Første run til den

senere runs 
#bash "$HOME/Downloads/Fysik24/start.sh"

Første start kræver Python 3.10–3.13 og internet til installationen.
Lad Terminal stå åben. Hvis browseren ikke åbner, så brug adressen i Terminal.
Kør programmet uden internet inden en prøve for at kontrollere installationen.
Regneren og PG-hæftet virker lokalt. Links til andre PDF'er kræver internet.

På Windows kan du udpakke mappen og åbne PowerShell i Fysik24.
Med Python 3.12 installeret kan du køre

py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run app.py
