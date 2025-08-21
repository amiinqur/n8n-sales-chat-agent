# WhatsApp Chat Sales AI Agent (n8n)

This project is an automated AI-powered sales agent that interacts with customers over WhatsApp. Built using **n8n workflows** and integrated with AI agents, the system can respond to customer inquiries, provide stock details, and maintain conversation context.  

---

## Project Description

The WhatsApp Chat Sales AI Agent enables businesses to automate customer interactions while providing accurate, context-aware responses. The agent is designed to handle real-time communication, retain chat history, and deliver personalized sales support without manual intervention.  

Key features:  
- **Automated WhatsApp interactions** triggered by incoming messages.  
- **AI-driven responses** that understand customer queries and provide accurate information.  
- **Knowledge base integration** with Supabase vector store containing stock, company, and product information.  
- **Memory retention** to keep track of chat history and maintain context.  
- **Webhook-based architecture** for real-time messaging and reply delivery.  

---

## Workflow Overview

The system operates as follows:

1. **Webhook Listener**  
   - Listens for incoming WhatsApp messages.  
   - Triggers the n8n workflow whenever a new message is received.  

2. **Message Processing**  
   - Incoming messages are sent to the AI agent for analysis.  
   - The agent references the **Supabase vector store** for product and company information.  
   - Context from previous conversations is retained via the AI memory module.  

3. **Generate Reply**  
   - The AI agent generates an appropriate and context-aware response.  
   - Replies are optimized for sales and customer engagement.  

4. **Respond via Webhook**  
   - The generated reply is sent back to the webhook, which delivers it to the customer over WhatsApp.  

---

## Technology Stack

- **n8n** – Workflow automation and orchestration.  
- **WhatsApp Web / WhatsApp Business API** – For receiving and sending messages.  
- **AI Agent (LLM integration)** – Processes messages, generates replies, and manages chat context.  
- **Supabase Vector Store** – Stores company, stock, and product information for AI retrieval.  
- **Memory Module** – Maintains conversation history for context-aware responses.  
- **Webhook Integration** – Handles incoming and outgoing messages in real-time.  


## Repository Structure

