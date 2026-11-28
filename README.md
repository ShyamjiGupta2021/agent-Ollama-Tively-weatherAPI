# agent-Ollama-Tively-weatherAPI
In this Repo I've build an AI Agent which uses Ollama ( llama 3.1:8b) LLM model and Tively &amp; Weather API as a Tools




<---------> code <-------->

from langchain_ollama import ChatOllama
from langchain.agents import create_agent
from langchain_core.tools import tool
import requests
from langchain_tavily import TavilySearch


@tool
def weatherSearch(city:str):
    """This tool is for the Weather Analysis of particular location"""

    url = f'https://api.weatherapi.com/v1/current.json?key=a299433cf09d4686bf964729262611&q={city}'

    request = requests.get(url)

    return request.json()


@tool
def webSearch(input:str):
    """This is the web search tool"""
    search = TavilySearch(
        max_results=5,
        topic="general",  # Options: "general", "news", "finance"
        search_depth="basic",  # "basic" costs 1 credit; "advanced" costs 2 credits        
    )

    res = search.invoke({'query':input})
    return res

    


llm = ChatOllama(model='llama3.1:8b')

agent = create_agent(model=llm,
                     tools=[weatherSearch,webSearch],
                     system_prompt="you are the tutor and have to answer the evry query!")

while True:  
    query = input()

    print("User: ", query)

    if query.lower() in ['bye']:
        break

    # streaming the users query (means, as the llm generates the token for the answer, the user will able to see the each of the token generated )
    # in simpilar words the user will see the real time answer !
    
    res = agent.stream({"messages":[{'role':'user',"content":query}]},stream_mode="messages")

    for token, metadata in res:
        # Only print tokens coming from the LLM node (ignores raw tool JSON outputs)
        if metadata.get("langgraph_node") == "model" and token.content:
            print(token.content, end="", flush=True)

    print("\n")


    
    


<--------> output as the user asks the questions <--------->


User:  hello
Hello! It seems like you said "hello" without specifying a particular meaning or context. There are many different possible interpretations of the word "hello," depending on the context in which it's used. Here are a few possible meanings:

* A greeting: "Hello" is often used as a way to greet someone, either in person or over the phone.
* A way to get someone's attention: "Hello" can also be used to get someone's attention, similar to saying "excuse me" or "hello, is anyone there?"
* A musical term: There is a song called "Hello" by Adele, which is a popular hit.
* A word with multiple etymologies: The word "hello" has multiple possible origins, including a possible connection to the Old English word "halow" and the Dutch word "hallo."

If you could provide more context or clarify what you mean by "hello," I'd be happy to try and provide a more specific answer.

User:  what is the current weather of electronic city
Based on the tool call response, I can see that the current weather in Electronic City is sunny with a temperature of 12.1°C (53.7°F). The wind speed is 15.8 km/h (9.8 mph), and the humidity is 74%. There is no precipitation expected.

User:  will there be rain
It is unlikely to rain today in your current location, with a 18% chance of precipitation.

User:  what is the current weather of bengaluru
The current weather in Bengaluru is:

* Temperature: 26.8°C
* Humidity: 53%
* Wind: 6.5 mph (10.4 km/h) from the East
* Precipitation: 0.03 mm
* Cloud cover: 75%
* UV index: 1.5
* Wind chill: 26.8°C
* Feels like: 27.4°C

It is currently a partly cloudy day with patchy rain nearby.

User:  which party won the mid term election of america in 2026
The Democrats won the midterm election in America in 2026, taking control of Congress and gaining seats in the Senate and the House. According to the results, Democrats picked up a string of victories in Republican strongholds, including Texas, Ohio, and Kansas. The party also gained seats in the House, with many districts that Trump won by double digits shifting towards Democrats.

User:  what's the currnet indian news
The current Indian news includes the following:

* The Union Cabinet has approved a 50 per cent increase in seats and a 25-year freeze in delimitation legislation.
* The Women's Reservation Bill has been passed as the 106th Constitutional Amendment Act in 2023.
* The Congress has vowed to fight the Delimitation Bill 'tooth and nail' and mobilize Opposition parties against it.
* The BRS supports delimitation with the condition that there should be no reduction in South's share.
* The President has recommended the Lok Sabha to consider the delimitation bill ahead of Parliament sitting.
* The INDIA bloc seeks unchanged Lok Sabha strength, women's quota within existing seats.
* The number of drug seizure cases involving drones has risen from three in 2021 to 179 in 2024.
* Eknath Shinde's Defence As Sena Leader Lands In Bal Thackeray Photo Row.
* Kala Pani To New Prison Policy: Andaman-Nicobar To Scrap 130-Year-Old Prisons Act.
* Conversations with SP leaders suggest it is highly unlikely that the number of seats offered to the Congress will reach triple digits.
* Azam Khan Walks Out Of Jail After Getting Bail In Money Laundering Case.

These are some of the current news stories in India.

User:  what the current price of rupee initerms of dollar
The current price of rupee in terms of dollar is 1 USD = 94.66 INR. However, please note that exchange rates can fluctuate constantly and may vary depending on the source and the time of the query.

User:  bye
