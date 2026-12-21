# ACE-U Trust Demo

**A Dockerized, synthetic-profile API for exploring the ACE-U concept.** It exposes three fictional profiles and returns separate, explainable examples for Authenticity, Credibility, Empathy, and Uniqueness.

## Framework and limits

ACE-U is a conceptual framework with four separate, non-compensatory checks: a strong dimension does not make up for a weak one. This demo returns an illustrative index for each dimension; it does not combine them into an overall trust score or rank.

The framework and these example indices are not empirically validated. All profiles and evidence in this demo are synthetic. Do not submit real people's profiles or use these outputs for hiring, access, security, or other decisions about people.

## Run the demo

You need Docker Desktop or Docker Engine with the Compose plugin.

```bash
docker compose up --build -d
```

The API listens on `http://localhost:8000`. Try these endpoints:

```bash
curl -sS http://localhost:8000/health
curl -sS http://localhost:8000/profiles
curl -sS http://localhost:8000/profiles/builder/aceu
```

Open [http://localhost:8000/docs](http://localhost:8000/docs) for interactive API documentation. Stop the container with:

```bash
docker compose down
```

### Example output

`GET /profiles/builder/aceu` returns the four dimensions independently. Its example indices are `authenticity: 1.0`, `credibility: 0.4`, `empathy: 0.75`, and `uniqueness: 0.7`. Each dimension also includes an explanation, evidence count, and coverage note. An empty evidence category is `null`, not a score of zero.

## Related Entra project

The separate read-only Microsoft Entra workload-identity package is documented and maintained in the canonical [`entra-trust-demo` repository](https://github.com/sanandani/entra-trust-demo). Its weighted v0.1 triage band is a pragmatic heuristic, not an ACE-U assessment; it is separate from this demo's four illustrative dimensions.

## Development

Python 3.10 or newer is required for the test and CLI tooling.

```bash
python -m pip install '.[dev]'
pytest
```

The FastAPI example is implemented in `main.py` and `scoring.py`. The Docker image runs that API as a non-root user.

## License

MIT. See [LICENSE](LICENSE).
