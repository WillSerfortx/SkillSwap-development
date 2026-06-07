# SkillSwap ⏳ 

SkillSwap is a peer-to-peer time-banking marketplace where time acts as currency. In this cooperative community economy, users trade skills without traditional money—one hour of service equals one Time Credit (TC).

## 🚀 Core Features

*   **Skill Marketplace:** Post, request, and search for various services.
*   **Time Credit Wallet:** Comprehensive ledgers tracking all incoming and outgoing credit exchanges.
*   **Microloans & Credit Score:** Borrow credits with dynamic limits based on user reliability scores, including automated penalty locks.
*   **Community Board & Chat:** A general help board and real-time P2P messaging system.
*   **Admin Suite:** Multi-functional console supporting platform analytics, dispute resolutions, and transaction simulators.

## 🛠️ Technologies Used

*   **Frontend:** HTML5, Vanilla CSS3 (custom styling system, Google Fonts: Plus Jakarta Sans & Inter, glassmorphism, responsive layouts), Vanilla JavaScript
*   **Backend:** PHP (session authentication, dynamic templates, API endpoints for messaging and notifications)
*   **Database:** MySQL (relational schema heavily utilizing Stored Procedures and Triggers)

## 🏗️ Architecture & Development Process

The development process prioritized a secure, logic-driven foundation:
1.  **Database First:** Designed a relational, trigger-heavy MySQL schema to establish core business rules.
2.  **Backend Foundation:** Established PHP session management and routing.
3.  **Frontend Integration:** Built a custom vanilla CSS system and integrated dynamic frontend pages.
4.  **Testing:** Executed using custom stress-test and verification scripts.

### 🔐 Database-Tier Logic
To handle core business logic securely, the database relies on:
*   **Stored Procedures:** `sp_book_session`, `sp_request_loan` (preventing race conditions and double-spending).
*   **Triggers:** `trg_after_session_rated`, auditing logs (real-time logging of user activity).

## 💡 Key Learnings

*   **Database-Tier Logic:** Shifting transaction checks directly to MySQL Stored Procedures is highly effective for preventing race conditions and double-spending.
*   **Virtual Economics:** Structuring borrowing limits and penalties requires careful balance to avoid inflation or deflation in a closed economy.
*   **Auditing & Security:** Implementing real-time logging via database triggers provides robust security and tracking for user activity.


  ##   Installation and Setup

1. Download or clone the project from the GitHub repository.

   ```bash
   git clone <repository-url>
   ```

2. Extract the project files (if downloaded as a ZIP) and place the project folder inside the `xampp/htdocs` directory.

3. Open the **XAMPP Control Panel** and start **Apache** and **MySQL**.

4. Open your browser and navigate to:

   ```text
   http://localhost/project-folder-name
   ```

5. Replace `project-folder-name` with the name of the project folder.

The application should now be running on your local server.
