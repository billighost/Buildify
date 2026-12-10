# Buildify

Buildify estimates blocks, cement, and sand from a project's wall dimensions and openings. Users can save estimates, compare projects, share them with teammates, and export a materials list or PDF report.

## Run locally

Use Python 3 and an activated virtual environment. Install the dependencies and open the Flask shell from the repository root.

```sh
python -m pip install -r requirements.txt
python -m flask --app run shell
```

On the first run, create the database tables in the Flask shell.

```pycon
>>> db.create_all()
>>> exit()
```

Start the application with `python run.py` and open [localhost on port 5000](http://localhost:5000/).

The default database is SQLite. Set `DATABASE_URL` to use another SQLAlchemy-compatible database. PDF generation uses WeasyPrint, which may require additional system libraries. [WeasyPrint installation guide](https://doc.courtbouillon.org/weasyprint/stable/first_steps.html#installation)

## Find the code

| Path | Purpose |
| --- | --- |
| `app/utils/calculator.py` | Wall areas, openings, block quantities, cement, and sand |
| `app/projects/` | Estimate creation, comparison, sharing, and exports |
| `app/teams/` | Team membership and invitations |
| `app/models.py` | Project, user, and collaboration data |
