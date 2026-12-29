# 3_llm_demo
import streamlit as st
from langchain_groq import ChatGroq
from langchain_core.prompts import PromptTemplate

llm = ChatGroq(groq_api_key="API Key",
               model="openai/gpt-oss-20b")
# Define the prompt template
prompt_temp = PromptTemplate(
    input_variables=["country"],
    template="""You are an expert in traditional cuisines. 
    You provide information about a specific dish from a specific country. 
    Answer the question: what is the traditional cuisine of {country}? 
    display only 3 famous veg and 3 non veg dish.....
    """
)
# Streamlit UI
st.title("Cuisine Info")
country = st.text_input("Enter the country?")
generate = st.button("Generate")
if country and generate:
    # Invoke Groq LLM
    response = llm.invoke(prompt_temp.format(country=country ))
    st.write(response.content)
