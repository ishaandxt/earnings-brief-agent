
# Earnings Brief Agent

An AI-powered financial research agent that generates structured, source-backed corporate earnings briefs from a single stock ticker.

Developed at the University of Florida as part of IDS 4930 using RAIA Labs.

## Project Overview

Researching corporate earnings often requires navigating multiple financial reports, investor relations websites, and market analysis platforms.

The Earnings Brief Agent simplifies this process by automatically identifying the latest available earnings report, extracting key financial metrics, and generating a concise earnings summary with supporting sources.

The project combines artificial intelligence, financial data analysis, prompt engineering, and information verification.

## Key Features

- Single stock ticker input
- Automatic identification of the latest fiscal quarter
- Verification using official earnings releases and SEC filings
- Revenue and year-over-year growth analysis
- GAAP and adjusted diluted earnings per share (EPS)
- Management outlook and guidance
- Two key developments for investors to monitor
- TradingView technical rating integration
- Source citations and verification safeguards
- Fallback responses when information cannot be verified

## Agent Architecture

```mermaid
flowchart TD
    A[User enters stock ticker] --> B[Identify company and fiscal quarter]
    B --> C[Retrieve official financial sources]
    C --> D[Verify earnings information]
    D --> E[Extract key financial metrics]
    E --> F[Retrieve technical rating]
    F --> G[Generate structured earnings brief]
    G --> H[Provide source links and limitations]
```

## Technologies and Methods

| Technology | Application |
|---|---|
| RAIA Labs | AI agent development |
| Large Language Models | Financial information extraction and summarization |
| Prompt Engineering | Agent behavior and output structure |
| Web Search | Financial information retrieval |
| SEC Filings | Financial source verification |
| Investor Relations | Official earnings information |
| TradingView | Technical analysis reference |

## RAIA Components

### Agent Instructions

Defined the agent's responsibilities, ticker-based input, reporting requirements, source priorities, and output formatting.

### Web Search and Source Verification

Established a source verification process that prioritizes official company earnings releases and SEC filings.

### Testing and Refinement

Evaluated agent responses across multiple publicly traded companies and refined instructions to improve consistency and technical-rating verification.

## Testing and Evaluation

The agent was tested using three major publicly traded companies:

| Company | Ticker | Structured Earnings Brief |
|---|---|---|
| NVIDIA | NVDA | Generated |
| Apple | AAPL | Generated |
| Microsoft | MSFT | Generated |

### Evaluation Results

| Evaluation Metric | Result |
|---|---|
| Structured brief coverage | 3/3 |
| Official source link inclusion | 3/3 |
| Key monitoring points inclusion | 3/3 |
| Initial monthly technical rating agreement | 0/1 |
| Daily technical rating agreement after refinement | 1/1 |

These results demonstrate initial functionality on a limited test set. Individual financial figures were not independently audited, and further testing is required to establish overall accuracy and reliability.

## Challenges and Limitations

- Identifying the correct fiscal quarter across different companies
- Ensuring financial information is current and verifiable
- Distinguishing GAAP and adjusted financial metrics
- Retrieving accurate TradingView technical ratings
- Managing inconsistent or unavailable external information
- Reducing the risk of AI-generated inaccuracies

A discrepancy in the initial technical rating prompted refinement of the verification instructions and the introduction of a daily-rating fallback.

When information cannot be verified, the agent is instructed to communicate uncertainty rather than generate unsupported claims.

## Future Improvements

- Integrate dedicated financial data APIs
- Expand testing across more companies and industries
- Automate financial metric validation
- Add historical earnings comparisons
- Develop an interactive financial dashboard
- Introduce automated evaluation and regression testing
- Improve technical analysis integration


## Project Resources

| Resource | Link |
|---|---|
| Live Agent | [Launch Agent](demo.md) |
| Project Presentation | [View Presentation](docs/project-presentation.pdf) |
| Agent Instructions | [View Prompts](prompts/agent-instructions.md) |
| Screenshots | [View Screenshots](screenshots/) |
| NVIDIA Example | [NVDA](examples/NVDA.md) |
| Apple Example | [AAPL](examples/AAPL.md) |
| Microsoft Example | [MSFT](examples/MSFT.md) |

## Application Preview

### Agent Interface

![Agent Interface](screenshots/agent-home.png)

### Sample Earnings Brief

![Sample Output](screenshots/sample-output.png)


## Skills Demonstrated

- AI Agent Development
- Prompt Engineering
- Financial Data Analysis
- Information Retrieval
- Source Verification
- AI Model Evaluation
- Analytical Problem Solving
- Responsible AI Development

## Disclaimer

This project was developed for educational and research purposes. Generated outputs are not intended to constitute investment advice.

## Author

**Ishaan Dixit**

Computer Science | University of Florida

[LinkedIn](https://www.linkedin.com/in/ishaan-dixit/) |
[GitHub](https://github.com/ishaandxt)


<!-- # earnings-brief-agent
AI-powered financial research agent that analyzes corporate earnings, verifies financial data, and generates structured earnings briefs.
--!>
