# **GitHub Repositories Data Pipeline**
This involves building a data pipeline that interacts with the GitHub API to fetch and store repository metadata for a specified user or organization. The pipeline:

* Authenticates using a personal GitHub token.
* Queries the GitHub API for repository data.
* Handles pagination for large sets of repositories.
* Parses and structures the JSON response.
* Saves the final dataset to a CSV file.

## 🧾 **Dataset Description**

The dataset consists of public repositories fetched from GitHub using the endpoint:

```
https://api.github.com/users/{username}/repos
```

### Fields Extracted:

* `name`: Repository name
* `url`: HTML URL of the repository
* `description`: Short repo description
* `language`: Main programming language used
* `stars`: Number of stars
* `forks`: Number of forks
* `created_at`: Repository creation date

---

## ⚙️ **Pipeline Steps**
### 1. **Authentication**

* Used a GitHub personal access token (PAT) to authenticate requests.
```bash
  GITHUB_TOKEN = 'github_pat_xxxxxxxxxxxx_xxxxxxxxxxxxxxx'
```
  NOTE: Use your own PAT token
* The token is passed via the `Authorization` header.

### 2. **Request Configuration**

* Constructed the URL using the GitHub username.
* Used `per_page=100` to fetch the maximum number of repositories per page.

### 3. **API Call**

```python
response = requests.get(url, headers=headers)
```

* Checked the `status_code` for success.
* Parsed the response JSON to extract repository metadata.

### 4. **Data Parsing and Storage**

* Stored metadata in a list of dictionaries.
* Converted the list to a `pandas.DataFrame`.
* Saved the final data to a CSV file:

```python
df.to_csv(f'{username}.csv', index=False)
```

---

## 🔁 **Pagination Handling**

* The current implementation fetches up to 100 repositories using the `per_page=100` parameter.

---

## 🛑 **Error Handling**

* Basic `status_code` check is implemented.

---

## 📄 **Output File**

The final output is a file:
📂 A csv file with the name of the specified github account — containing structured repository metadata.
Example:  
```bash
Maliyabwana.csv
