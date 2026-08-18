# AWS Customer Support Agent

> AI-powered customer support agent built with Strands Agents, Amazon Bedrock, AgentCore Memory, and AgentCore Runtime.

AWS Customer Support Agent is an AI-powered support solution designed to provide personalized responses using customer context and repository-based knowledge.

The agent combines:

- **Strands Agents** for agent orchestration
- **Amazon Bedrock** for foundation model inference
- **AgentCore Memory** for short-term and long-term customer context
- **GitHub repositories** as a configurable knowledge source
- **AgentCore Runtime** for serverless agent deployment
- **AWS CDK** for infrastructure deployment

The project is designed to provide a practical, serverless architecture for building AI-powered customer support applications on AWS.

---

## Features

### 📚 Repository-Based Knowledge

The agent can retrieve information from documentation stored in a GitHub repository.

You can configure:

- Repository URL
- Knowledge directory
- Document sources

This allows the same agent architecture to be adapted to different knowledge bases.

### 🧠 Conversation Memory

Customer context can be maintained using AgentCore Memory.

The implementation supports:

- **Short-Term Memory (STM)** for conversation history
- **Long-Term Memory (LTM)** for extracted customer information

This enables the agent to provide more context-aware responses across conversations.

### ☁️ Serverless Deployment

The agent runs on **AgentCore Runtime**, providing managed execution and automatic scaling without requiring developers to manage the underlying container infrastructure.

### 🚀 One-Click Deployment

The project provides an AWS CloudFormation deployment option for quickly creating the required infrastructure.

### 🏗️ Infrastructure as Code

AWS CDK is used to define and deploy the infrastructure, including:

- AgentCore Runtime
- IAM roles
- ECR resources
- CloudWatch logging
- X-Ray tracing

---

# Architecture

The application consists of several major components:

```text
                    Customer
                       │
                       ▼
                Support Agent
                       │
                ┌──────┴──────┐
                │             │
                ▼             ▼
        Knowledge Source   AgentCore Memory
                │             │
                ▼             ├── STM
          GitHub Repository   └── LTM
                │
                ▼
         Amazon Bedrock
                │
                ▼
       AgentCore Runtime
                │
                ▼
          AWS Infrastructure