
# Customer Support Chatbot (Groq + Tool Calling + SQLite)

This project implements a **customer support chatbot** that can understand user queries, fetch order status, and create support tickets using real database actions.
The entire project is built inside a **Jupyter Notebook**, making it easy to run, modify, and experiment with.

---

## Features

* **LLM-powered chatbot** using Groq’s LLaMA model
* **Tool Calling** to execute functions such as:

  * Fetching order status from the database
  * Creating a new support ticket
* **SQLite database integration** to store orders and tickets
* **Natural language interface** for asking support-related questions
* Clean and modular code inside a single notebook

---

## Tech Stack

| Component     | Technology                     |
| ------------- | ------------------------------ |
| LLM           | Groq API (LLaMA 3.1 8B / 70B)  |
| Backend Logic | Python                         |
| Database      | SQLite                         |
| Notebook      | Jupyter / Google Colab         |
| Tools         | Function calling with Groq API |

---

## Project Workflow

1. **Install required libraries**
   Includes Groq Python SDK and SQLite setup.

2. **Create and seed the SQLite database**
   Example tables:

   * `orders`
   * `tickets`

3. **Define tool functions**

   * `get_order_status(order_id)`
   * `create_ticket(issue_description)`

4. **Register tools with the Groq model**
   Agents automatically decide when to call tools.

5. **Chat loop**
   Users can ask:

   * “Where is my order 1?”
   * “Create a ticket for a damaged product.”
   * “Track order 5.”

6. **LLM outputs**

   * Either a normal text response
   * Or a structured tool call that the notebook executes

---

## How to Run

1. Open the notebook in **Google Colab** or **Jupyter Notebook**.
2. Install dependencies:

```bash
pip install groq
```

3. Add your Groq API key:

```python
import os
os.environ["GROQ_API_KEY"] = "your_api_key_here"
```

4. Run all cells in order.

5. Start chatting:

```python
agent("Where is my order 1?")
```

---

## Example Queries

```text
Where is my order 3?
Create a ticket for missing accessories.
Track my parcel for order 5.
```

---

## Project Structure

```
project.ipynb       # Main notebook
README.md           # Documentation
orders.db           # SQLite database (auto-created)
```

---

## Future Improvements

* Add authentication for multiple users
* Integrate more tools (refunds, cancellations)
* Add optional UI using Gradio or Streamlit
* Multi-agent workflows

---

## License

This project is open-source for educational and personal use.

---
