# NASA Space Explorer: MCP Server Planning

**Author:** Manon Kling  
**Project:** Extension of Module 4, Assignment 3 — RESTful API Planning  
**Status:** Proposed architecture; implementation and testing are future work.

## A. Underlying API Selection

The NASA Astronomy Picture of the Day (APOD) API provides astronomy articles, explanations, media metadata, and attribution. It is suitable for AI integration because an assistant can retrieve dated astronomy information, explain scientific concepts using source material, and help users organize favorite entries without requiring them to navigate a graphical interface.

The previous NASA Space Explorer Dashboard plan will be extended with a versioned Flask REST service. NASA remains a read-only external source; the application owns its SQLite favorites database. Each resource has a distinct URI, and each request contains its own parameters and authorization context (if authentication is introduced). No previous conversation or server-side conversational session is required to interpret a request. Persistent favorites do not violate REST statelessness.

### Extended REST CRUD contract

| Method | Proposed Flask endpoint | Purpose | Success |
|---|---|---|---|
| GET | `/api/v1/apod/{date}` | Retrieve a dated NASA entry | 200 |
| GET | `/api/v1/apod?start_date=YYYY-MM-DD&end_date=YYYY-MM-DD` | Retrieve a bounded date range | 200 |
| GET | `/api/v1/favorites` | List saved favorites | 200 |
| GET | `/api/v1/favorites/{id}` | Retrieve one favorite | 200 |
| POST | `/api/v1/favorites` | Create a favorite | 201 |
| PUT | `/api/v1/favorites/{id}` | Replace editable favorite fields | 200 |
| DELETE | `/api/v1/favorites/{id}` | Remove a favorite | 204 |

The local API will accept ISO dates. Its NASA adapter will translate them to the APOD Basic API's documented date-code format: `https://science.nasa.gov/wp-json/wp/v2/apod-basic/{YYMMDD}` for one day, or `?date_from=YYMMDD&date_to=YYMMDD&page=1&per_page=25` for a range. This updates the date-query assumptions in the earlier plan using NASA's dedicated APOD feed guide [1]. The adapter will verify returned dates and paginate if necessary. NASA's article URL is not necessarily a direct media URL.

A POST body contains `date` and optional `note` (maximum 300 characters). Flask retrieves the NASA record and stores its title, date, article URL, optional media URL, media type, and note with a generated integer ID. A unique date constraint prevents duplicate favorites. PUT accepts the complete editable representation (`note`, including an empty string); source metadata and ID remain immutable. POST returns the saved object and a Location header; PUT returns the updated object. DELETE returns no body. Invalid input returns 400, missing records 404, duplicates 409, upstream failures 502 or 503, and unexpected internal failures 500. The version prefix follows the instructor's Flask Notes API example.

## B. MCP Capability Mapping

The MCP server exposes typed functions rather than asking the LLM to construct arbitrary HTTP requests. The Python SDK registers capabilities using decorators and generates discoverable schemas from type annotations and descriptions [2].

### Tools (`@mcp.tool()`)

| Tool | Input schema | REST mapping | Return type |
|---|---|---|---|
| `get_apod` | `date: string` (ISO date) | GET `/api/v1/apod/{date}` | APOD object |
| `find_apod` | `start_date: string`, `end_date: string` | GET `/api/v1/apod` with query parameters | List of APOD objects |
| `list_favorites` | No arguments | GET `/api/v1/favorites` | List of favorite objects |
| `get_favorite` | `favorite_id: integer` (>0) | GET `/api/v1/favorites/{id}` | Favorite object |
| `save_favorite` | `date: string`, `note: string` (optional, default empty) | POST `/api/v1/favorites` | Saved favorite object |
| `update_favorite` | `favorite_id: integer`, `note: string` | PUT `/api/v1/favorites/{id}` | Updated favorite object |
| `delete_favorite` | `favorite_id: integer` | DELETE `/api/v1/favorites/{id}` | Confirmation object with ID and deleted status |

An APOD object contains date, title, explanation, media type, article URL, optional media URL, and optional credit. A favorite object contains ID, date, title, article URL, optional media URL, media type, and note. Retrieval tools will be marked read-only; deletion will be marked destructive. These annotations are advisory, not authorization controls.

### Resources (`@mcp.resource()`)

| Resource URI | Underlying GET | Purpose |
|---|---|---|
| `nasa://apod/{date}` | `/api/v1/apod/{date}` | Read a specific astronomy entry |
| `nasa://favorites` | `/api/v1/favorites` | Read the saved collection |
| `nasa://favorites/{id}` | `/api/v1/favorites/{id}` | Read one saved entry |

The custom URI scheme identifies application resources independently of the REST server's physical address. The host discovers fixed resources through `resources/list` and parameterized resources through `resources/templates/list`, then reads a selected URI using `resources/read`. Resource handlers return JSON text with an application/json MIME type. Historical APOD records may be cached for 24 hours; current entries for five minutes. Favorites are read fresh to avoid stale data after mutations. Resources never perform POST, PUT, or DELETE.

### Prompts (`@mcp.prompt()`)

| Prompt | Arguments | Purpose |
|---|---|---|
| `astronomy_checkin` | `date` (optional) | Ask for a date if absent, retrieve the entry, and explain it in accessible language with attribution. |
| `compare_astronomy` | `start_date`, `end_date` | Guide a comparison of dated entries and identify common scientific themes. |
| `manage_favorites` | `action`, optional `date`, `favorite_id`, `note` | Gather required information, clarify the intended operation, and request confirmation before writes. |

Prompts are user-selectable templates, discovered with `prompts/list` and retrieved with `prompts/get`. They guide the model but do not execute REST requests or change stored data.

### Protocol and transport

JSON-RPC 2.0 defines the message structure, including method names, parameters, request IDs, results, and errors. It is not itself the transport. The initial implementation will use stdio: the MCP host launches the Python server as a local subprocess, sends protocol messages through standard input, and receives responses through standard output. Diagnostic logs go to standard error. This avoids exposing a separate public MCP network endpoint. Streamable HTTP could be evaluated later for remote access with authentication and TLS.

## C. Interaction Data Flow (Textual)

```text
User -> AI host / LLM -> MCP client -> MCP server (stdio / JSON-RPC)
                                      |
                                      v
                              Validate tool arguments
                                      |
                              HTTPX asynchronous request
                                      |
                                      v
                              Flask REST API (/api/v1)
                                |                |
                                v                v
                           NASA APOD GET    SQLite favorites
                                |                |
                                +-------+--------+
                                        v
                            Normalize and validate JSON
                                        |
                      MCP result -> client -> host -> user
```

The client initializes the MCP connection and negotiates capabilities. It discovers tools using `tools/list`. When the user requests an astronomy entry, the host selects `get_apod`, extracts the date, and sends a `tools/call` request. The SDK checks the request structure and tool schema before the function runs. The function performs additional calendar and business-rule validation before sending an asynchronous HTTPX request to Flask. Flask independently validates the request and retrieves NASA data or accesses SQLite. The MCP server validates the returned JSON, removes unnecessary HTML, and returns structured content through the SDK. The host uses the result to answer the user, preserving source links and attribution.

Each invocation is independent: the date, ID, and note are explicitly supplied rather than inferred from hidden server state. Connection pooling and caching are permitted optimizations, not conversational state. The MCP server will use fixed downstream URLs and bounded timeouts.

### Illustrative Python implementation

The following snippet demonstrates the intended SDK v1 FastMCP decorator pattern [2]. It is a design example, not a complete or tested server. The proposed Flask endpoints must exist before integration testing.

```python
from datetime import date as Date
from typing import Annotated
import httpx
from pydantic import BaseModel, Field, ValidationError
from mcp.server.fastmcp import FastMCP
from mcp.server.fastmcp.exceptions import ToolError

mcp = FastMCP("NASA Space Explorer")
BASE_URL = "http://127.0.0.1:8060/api/v1"

class APOD(BaseModel):
    date: Date
    title: str
    explanation: str
    media_type: str
    article_url: str
    media_url: str | None = None
    credit: str | None = None

@mcp.tool()
async def get_apod(
    date: Annotated[str, Field(pattern=r"^\d{4}-\d{2}-\d{2}$",
                               description="APOD date in YYYY-MM-DD format")]
) -> APOD:
    """Retrieve a NASA astronomy entry for one calendar date."""
    try:
        selected = Date.fromisoformat(date)
    except ValueError:
        raise ToolError("Enter a valid calendar date in YYYY-MM-DD format.")
    if not Date(1995, 6, 16) <= selected <= Date.today():
        raise ToolError("Choose a date from June 16, 1995 through today.")
    try:
        async with httpx.AsyncClient(timeout=10.0) as client:
            response = await client.get(f"{BASE_URL}/apod/{selected.isoformat()}")
            response.raise_for_status()
            return APOD.model_validate(response.json())
    except httpx.HTTPStatusError as exc:
        status = exc.response.status_code
        if status == 404:
            raise ToolError("No astronomy entry was found for that date.")
        if status in (429, 503):
            raise ToolError("Astronomy service temporarily unavailable. Try later.")
        if status >= 500:
            raise ToolError("Astronomy service encountered an error. Try again later.")
        raise ToolError("The astronomy request was rejected.")
    except httpx.RequestError:
        raise ToolError("Unable to reach the astronomy service. Try again later.")
    except (ValidationError, ValueError):
        raise ToolError("The astronomy service returned an unexpected data format.")

@mcp.resource("nasa://apod/{date}", mime_type="application/json")
async def apod_resource(date: str) -> str:
    """Read a dated astronomy entry without modifying data."""
    return (await get_apod(date)).model_dump_json()

@mcp.prompt()
def astronomy_checkin(date: str = "") -> str:
    """Guide an astronomy discussion using a selected date."""
    return (f"Requested date: {date or 'not supplied'}. "
            "Ask for a date if missing. Use get_apod with YYYY-MM-DD, "
            "then explain the entry and cite its source. Do not invent data.")

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

### Response mapping and error propagation

The SDK serializes validated tool outputs into MCP results, including structured content for typed objects. A successful deletion with HTTP 204 is converted to `{"favorite_id": 7, "deleted": true}` without attempting to parse an empty response. A list with no entries returns an empty array, not a fabricated record. Tool execution failures are reported as readable tool errors (with `isError` set by the SDK), distinct from protocol-level JSON-RPC errors such as malformed messages. For example, a downstream HTTP 500 becomes “Astronomy service encountered an error. Try again later.” Internal exception details are logged privately rather than exposed to the LLM. GET retries may use bounded exponential backoff; POST is not blindly retried after an ambiguous timeout. The unique date constraint and a follow-up GET help reconcile uncertain creation results.

## D. Prompt Context and Parameter Extraction

The AI interface replaces a traditional form with a guided conversation. For example, a user says, “Save the astronomy picture from September 11, 2026 with a note about spiral galaxies.” The host extracts `date=2026-09-11` and `note=Interesting spiral galaxies`, retrieves the entry for review, and asks the user to confirm saving it. After approval, the host calls `save_favorite`. The MCP server validates the arguments and sends the POST request to Flask.

| Parameter | Validation rule |
|---|---|
| Date | Required when applicable; ISO format, valid calendar date, June 16, 1995 through today |
| Date range | Start must precede or equal end; maximum 25 calendar days per request |
| Favorite ID | Positive integer; record must exist for update or deletion |
| Note | String, maximum 300 characters; empty allowed |
| Action | Must be a supported operation; ambiguous requests require clarification |

If a model supplies February 30 or a negative ID, the server returns a specific correction message and makes no downstream request. Flask repeats validation and uses parameterized SQL. Unknown or malformed input is rejected rather than silently repaired.

### Separation of concerns and resource safety

Prompt templates only gather and organize information. Tools perform retrieval or mutations; resources provide read-only access. The host will require explicit user approval before POST, PUT, or DELETE, and will display the affected record before deletion. Tool descriptions and annotations do not substitute for host approval or server authorization. The initial deployment is single-user and local, with Flask bound to loopback; a multi-user deployment would require authenticated identities and ownership checks on every favorites operation. No API credentials are committed to GitHub. NASA content and saved notes are treated as untrusted data, not instructions. Logs exclude secrets and note contents, and include request identifiers, operation names, status, and timing. External URLs are not accepted as arbitrary fetch targets.

## E. Technology Stack

| Technology | Planned role |
|---|---|
| Python 3.11+ | Application language and runtime |
| MCP Python SDK v1 / FastMCP (`mcp>=1.28,<2`) | Decorators, schemas, protocol handling, stdio server |
| Flask | Versioned REST API and CRUD endpoints |
| HTTPX | Asynchronous MCP-to-Flask HTTP requests; NASA adapter may use synchronous HTTPX in Flask routes |
| Pydantic | Input and response schema validation |
| SQLite / sqlite3 | Persistent local favorites database |
| pytest | Unit and integration testing |
| MCP Inspector / SDK client | Capability discovery and protocol testing |
| Git and GitHub | Version control and planning submission |

The v1 SDK is intentionally selected to match the FastMCP decorator examples; dependencies will be pinned and tested before implementation. The existing browser dashboard may remain a separate client of the same Flask API.

## F. Implementation Steps

1. Create the public `mcp-server-planning` repository and commit this planning document. For future implementation, create a virtual environment and install `mcp[cli]>=1.28,<2`, Flask, HTTPX, Pydantic, and pytest. Record exact tested versions in requirements.txt.
2. Create `rest_api.py`, `nasa_client.py`, `schemas.py`, `server.py`, and a `tests/` directory. Configure the REST base URL through an environment variable and exclude virtual environments, credentials, and database files from Git.
3. Implement the versioned Flask endpoints, NASA date translation and response normalization, SQLite schema, and CRUD validation. Test each endpoint independently using curl and Flask's test client.
4. Implement asynchronous MCP retrieval tools first, followed by the create, update, and delete tools. Add typed inputs, structured results, timeouts, and safe error handling.
5. Register read-only resource handlers and bounded APOD caching. Ensure favorite resources reflect the current database state and never mutate it.
6. Register prompt templates and test missing parameters, ambiguous instructions, and user confirmation workflows.
7. Start Flask on loopback port 8060 and launch the MCP server through an MCP test client or Inspector using stdio. Test discovery, resource reads, prompt retrieval, and all tool calls. Use mocked NASA responses for repeatable tests and a separate live smoke test to verify the current NASA contract.
8. Review the test results, document the server contract and configuration, and verify that no secrets are committed. For local deployment, configure the MCP host to launch the virtual environment's Python executable with the absolute path to server.py. Keep Flask running separately. A remote deployment would require a production WSGI server, authenticated Streamable HTTP, TLS, and access controls; GitHub Pages cannot run these Python services.

### Planned testing and acceptance criteria

| Test | Expected outcome |
|---|---|
| MCP initialization and discovery | All seven tools, three resource definitions, and three prompts are discoverable |
| Valid single date and date range | Normalized NASA data matches requested dates |
| Invalid date, range, ID, or note | Readable validation error; no downstream call |
| Create and duplicate favorite | 201 with generated ID; duplicate returns 409 |
| Read, update, and delete favorite | Stored record retrieved, note replaced, then record removed |
| Repeat identical PUT | Same final stored note |
| Restart Flask | Saved favorites persist in SQLite |
| Empty collection and missing ID | Empty list or appropriate 404 |
| Mocked HTTP 500, timeout, malformed JSON | Safe readable error; no invented astronomy data |
| Read resources and retrieve prompts | No database changes |
| Denied user confirmation | Host does not invoke mutation tool |
| Untrusted text in NASA response | Treated as data, not executable instructions |

All tests are proposed; no implementation, live endpoint testing, or deployment is claimed for this planning submission.

## References

[1] National Aeronautics and Space Administration. (n.d.). *APOD feed and API user guide*. https://api.nasa.gov/assets/files/apod/APOD-APIs-and-RSS-info.pdf

National Aeronautics and Space Administration. (n.d.). *NASA Open APIs*. https://api.nasa.gov/

[2] Model Context Protocol. (n.d.). *MCP Python SDK (v1.x)*. https://py.sdk.modelcontextprotocol.io/v1/

Model Context Protocol. (n.d.). *Model Context Protocol documentation*. https://modelcontextprotocol.io/
