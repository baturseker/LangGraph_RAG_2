## RAG System with LangChain, LangGraph & InMemoryVectorStore
In this guide we’ll build an app that answers questions about the website's content. This guide extends previous [LangGraph_RAG](https://github.com/baturseker/LangGraph_RAG) to accommodate conversation-style interactions and multi-step retrieval processes.


### Our graph will consist of three nodes:
- A node that fields the user input, either generating a query for the retriever or responding directly
- A node for the retriever tool that executes the retrieval step
- A node that generates the final response using the retrieved context

### Overview
- Get web page content with filtering content of specified classes
- Chunk & Embed results and insert to InMemoryVectorStore
- Support conversational experiences responding to generic greetings that may not require a retrieval step
- Ask questions about the website's content with using multi-step retrieval processes

