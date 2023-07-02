> If you can understand any bizarre or novel state without needing to ship new code, you have observability. -- Observability Engineering

# Intro
We use [OpenTelemetry](https://opentelemetry.io/docs/what-is-opentelemetry/) to generate, collect and export telemetry data (metrics, logs and traces). OpenTelemetry, also known as OTel for short, is a vendor-neutral, open-source observability framework. As an industry-standard, it's natively supported by a number of vendors, and currently at the moment we export this telemetry data to [Honeycomb](https://www.honeycomb.io/), our choice for a commercial observability back-end. -- [RFC](https://github.com/cbgradschool/proximity-service/discussions/22)

---- 
### Configuration
**Automatic**
Refers to instrumentation that is automatically configured for you without having to write any code.

**Manual**
-> `ODD (Observability Driven Development)`

### Queries

### ODD (Observability Driven Development)
Focuses on defining instrumentation to determine what's happening in relation to a requirement before any code makes it to production. In the same way that you write tests to account for known knowns, instrumentation allows you to account for the unknown unknowns which by extension helps you answer the question:
> "How will I know when this isn't working?"


#### Below are some conventions that we should follow when developing features:
+ Split I/O bound tasks into separate sub tasks and instrument each individually.

❌
```rust
#[tracing::instrument(name = "Fetch a single Owner resource")]
pub async fn get_owner(Path(id): Path<i32>, state: Extension<Arc<AppState>>) -> impl IntoResponse {
    let owner = sqlx::query!(r#"select id, name, email from "owners" where id = $1;"#, id,)
        .fetch_one(&state.db)
        .await
        .unwrap();

    (
        StatusCode::OK,
        Json(Owner {
            id: owner.id,
            name: owner.name,
            email: owner.email,
        }),
    )
}
```

✅
```rust
#[tracing::instrument(name = "SELECT a single owner")]
pub async fn select_owner(id: i32, db: &PgPool) -> Result<Owner, sqlx::Error> {
    let owner = sqlx::query!(r#"select id, name, email from "owners" where id = $1;"#, id,)
        .fetch_one(db)
        .await
        .map_err(|error| {
            tracing::error!("Failed to execute query: {:?}", error);
            error
        })?;

    Ok(Owner {
        id: owner.id,
        name: owner.name,
        email: owner.email,
    })
}

#[tracing::instrument(name = "GET a single Owner resource")]
pub async fn get_owner(
    Path(id): Path<i32>,
    state: Extension<Arc<AppState>>,
) -> Result<impl IntoResponse, impl IntoResponse> {
    match select_owner(id, &state.db).await {
        Ok(record) => Ok((StatusCode::OK, Json(record))),
        Err(error) => Err((
            StatusCode::INTERNAL_SERVER_ERROR,
            format!("Something happened: {:?}", error),
        )),
    }
}

```

**Notes:**
- I/O meaning interaction with devices such as a hard drive, network or database.
- All instrumentation concerns are visually separated by execution concerns.
- Following this pattern enables to create spans for each respective routine and enrich the span fields with relevant data.
- This lends itself to decoupling. 


