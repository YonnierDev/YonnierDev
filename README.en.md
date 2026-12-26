<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/portada-en-movil.svg">
  <img src="assets/portada-en.svg" width="100%" alt="Yonnier León, full stack developer in Popayán, Colombia. A point-of-sale receipt prints his stack: PostgreSQL, Node.js, React, an AI assistant on WhatsApp and Docker.">
</picture>
</p>

I build complete products, from the database to deployment, with attention to security, data integrity and operations. I mostly work with Node.js, TypeScript, React and PostgreSQL.

**[Leer este perfil en español](README.md)**

**[LinkedIn](https://www.linkedin.com/in/yonnier-leon-984305223/)** &nbsp;&nbsp; **[yonnierleon@gmail.com](mailto:yonnierleon@gmail.com)**

## Flash Factu

Two products of my own for two kinds of business in Colombia: those that **sell products** and those that **work by appointment**. I designed and built the APIs, databases, job queues, frontends, security, tests and self-managed deployment.

| | Point of sale and invoicing | Appointments on WhatsApp |
| :-- | :-- | :-- |
| **Who it is for** | Grocery, convenience and general stores | Beauty salons, nail studios, barbershops and similar |
| **What it solves** | Fast checkout, cash and stock control, and invoicing | Answering customers and filling the calendar without overlaps |
| **How it is used** | On the web, from a computer, tablet or phone | Customers write on WhatsApp; the owner runs it from their own WhatsApp or a small web CRM |

**[Try the POS demo](https://demo.flashfactu.com)** &nbsp;&nbsp; **[See the architecture](https://github.com/YonnierDev/flash-factu-showcase)** &nbsp;&nbsp; **[Visit flashfactu.com](https://flashfactu.com)**

### Point of sale and invoicing, for businesses that sell products

Barcode reader, scale, split payments, cash close, inventory and reports. It comes with electronic invoicing for DIAN, Colombia's tax authority (invoices, credit and debit notes), or as a basic plan with an internal receipt for businesses that are not required to issue e-invoices.

**An invoice is never duplicated, even if the network fails**

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/factura-en-movil.svg">
  <img src="assets/factura-en.svg" width="100%" alt="An invoice goes through four steps: sale at the POS, UBL 2.1 XML, XAdES-EPES signature and submission to DIAN. The connection fails while sending, the step runs again and there is still only one invoice.">
</picture>
</p>

In a real store, connections drop. Each step runs in a job queue and is idempotent, so it can run again without creating another invoice.

### Appointments on WhatsApp, for businesses that work by appointment

An AI assistant answers with the business's own information and books, moves or cancels appointments. It knows **how long each service takes** and each staff member's hours, so it only offers times that are really free. For now it works only on WhatsApp. In the small CRM, the owner sees the chats, the calendar and each customer's record, and can reply directly.

**The AI writes, the database decides**

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/asistente-en-movil.svg">
  <img src="assets/asistente-en.svg" width="100%" alt="Sample conversation: the customer asks for a haircut, the assistant sums up the appointment and asks for confirmation, and the database creates it only after validating that confirmation.">
</picture>
</p>

The model writes the messages, but it cannot create an appointment on its own. The two-step confirmation and the quota are enforced in the database, and health data never reaches the model.

### Decisions that protect money and data

| Risk | How I solve it |
| :-- | :-- |
| Rounding errors | Money is stored as integers |
| Two invoices with the same number | Number sequences use row locking |
| A retry that repeats an operation | Every step is idempotent |
| Changes without a trace | The audit log is immutable |
| Altered invoices | UBL 2.1 XML with an XAdES-EPES signature |

This is backed by more than 390 automated tests in point of sale and invoicing. Agenda has 178 API tests, more than 100 business rules in SQL and 38 conversation scenarios against the real model.

**Status:** under active development, going through DIAN enablement and talking with the first customers. The source code is private.

## Other projects

- **[Popayán Nocturna, API](https://github.com/YonnierDev/popnocturna)**: JWT authentication, email verification, roles and image uploads. Built with Node.js, Express, Sequelize.
- **[Popayán Nocturna, frontend](https://github.com/YonnierDev/frontendpopa)** ([demo](https://frontendpopa.vercel.app/login)): Protected routes and validated forms. Built with React 18, Vite, React Query.
- **[Red Sentinel](https://github.com/YonnierDev/red-sentinel)**: Detects Nmap-style network scans and classifies the risk with AI. Built with FastAPI, Node.js, PostgreSQL.

## What I work with

- **Backend**: Node.js, TypeScript, Python, FastAPI, Express.
- **Data**: PostgreSQL, Sequelize.
- **Frontend**: React, Vite, JavaScript.
- **Operations**: Docker, Linux, Git.
- **AI**: Coding assistants with large context, MCP, terminal and assisted git.

## Let's talk

If you need someone to take a product from the database to production, write to me at **[yonnierleon@gmail.com](mailto:yonnierleon@gmail.com)** or on **[LinkedIn](https://www.linkedin.com/in/yonnier-leon-984305223/)**.
