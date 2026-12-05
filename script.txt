// District Development and Budget Monitoring System (DDBMS)
// This version matches the element IDs in index.html.

document.addEventListener("DOMContentLoaded", () => {
    const projectForm = document.getElementById("projectForm");
    const projectTable = document.getElementById("projectTable");

    const budgetCard = document.getElementById("budget");
    const expenditureCard = document.getElementById("expenditure");
    const balanceCard = document.getElementById("balance");
    const utilisationCard = document.getElementById("utilisation");
    const totalProjectsCard = document.getElementById("totalProjects");
    const completedProjectsCard = document.getElementById("completedProjects");

    const STORAGE_KEY = "ddbms_projects_v1";
    let projects = loadProjects();

    function loadProjects() {
        try {
            const saved = localStorage.getItem(STORAGE_KEY);
            return saved ? JSON.parse(saved) : [];
        } catch (error) {
            console.error("Could not load saved projects:", error);
            return [];
        }
    }

    function saveProjects() {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(projects));
    }

    function formatMoney(amount) {
        return "MK " + Number(amount || 0).toLocaleString("en-MW", {
            minimumFractionDigits: 2,
            maximumFractionDigits: 2
        });
    }

    function updateDashboard() {
        const totalBudget = projects.reduce((sum, project) => sum + project.budget, 0);
        const totalExpenditure = projects.reduce((sum, project) => sum + project.expenditure, 0);
        const balance = totalBudget - totalExpenditure;
        const utilisation = totalBudget > 0 ? (totalExpenditure / totalBudget) * 100 : 0;
        const completed = projects.filter(
            project => project.status.toLowerCase() === "completed"
        ).length;

        if (budgetCard) budgetCard.textContent = formatMoney(totalBudget);
        if (expenditureCard) expenditureCard.textContent = formatMoney(totalExpenditure);
        if (balanceCard) balanceCard.textContent = formatMoney(balance);
        if (utilisationCard) utilisationCard.textContent = utilisation.toFixed(1) + "%";
        if (totalProjectsCard) totalProjectsCard.textContent = projects.length;
        if (completedProjectsCard) completedProjectsCard.textContent = completed;
    }

    function renderProjects() {
        if (!projectTable) return;

        projectTable.replaceChildren();

        if (projects.length === 0) {
            const row = document.createElement("tr");
            const cell = document.createElement("td");
            cell.colSpan = 6;
            cell.textContent = "No projects have been added yet.";
            row.appendChild(cell);
            projectTable.appendChild(row);
            return;
        }

        projects.forEach((project, index) => {
            const row = document.createElement("tr");

            const values = [
                project.name,
                project.sector,
                formatMoney(project.budget),
                formatMoney(project.expenditure),
                project.progress + "%",
                project.status
            ];

            values.forEach(value => {
                const cell = document.createElement("td");
                cell.textContent = value;
                row.appendChild(cell);
            });

            // Add a delete control inside the status cell so the table
            // continues to match the six columns in index.html.
            const statusCell = row.lastElementChild;
            const deleteButton = document.createElement("button");
            deleteButton.type = "button";
            deleteButton.textContent = "Delete";
            deleteButton.className = "delete-button";
            deleteButton.setAttribute("aria-label", "Delete " + project.name);
            deleteButton.addEventListener("click", () => {
                const confirmed = window.confirm("Delete this project from the dashboard?");
                if (!confirmed) return;
                projects.splice(index, 1);
                saveProjects();
                renderProjects();
                updateDashboard();
            });
            statusCell.appendChild(document.createTextNode(" "));
            statusCell.appendChild(deleteButton);

            projectTable.appendChild(row);
        });
    }

    if (projectForm) {
        projectForm.addEventListener("submit", event => {
            event.preventDefault();

            const name = document.getElementById("projectName")?.value.trim() || "";
            const sector = document.getElementById("sector")?.value || "";
            const budget = Number(document.getElementById("projectBudget")?.value);
            const expenditure = Number(document.getElementById("projectExpenditure")?.value);
            const progress = Number(document.getElementById("projectProgress")?.value);
            const status = document.getElementById("projectStatus")?.value || "";

            if (!name || !sector || !status) {
                alert("Please complete all required project details.");
                return;
            }

            if (!Number.isFinite(budget) || budget < 0 ||
                !Number.isFinite(expenditure) || expenditure < 0) {
                alert("Budget and expenditure must be valid non-negative numbers.");
                return;
            }

            if (!Number.isFinite(progress) || progress < 0 || progress > 100) {
                alert("Project progress must be between 0 and 100.");
                return;
            }

            if (expenditure > budget) {
                const proceed = window.confirm(
                    "Expenditure is higher than the approved budget. Do you want to add this project anyway?"
                );
                if (!proceed) return;
            }

            projects.push({
                id: Date.now(),
                name,
                sector,
                budget,
                expenditure,
                progress,
                status
            });

            saveProjects();
            renderProjects();
            updateDashboard();
            projectForm.reset();
        });
    }

    renderProjects();
    updateDashboard();
});
