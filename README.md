# expense-tracker
import base64                                                            
    import json                                                              
    import os                                                                
    import sys                                                               
    import urllib.request                                                    
    from urllib.error import HTTPError                                       
                                                                             
    FILES_TO_PUSH = ["expense_tracker.py", "expenses.json", "index.html",    
  "README.md", ".gitignore", "requirements.txt"]                             
    REPO_NAME = "antigravity-event-talks-app"                                
                                                                             
    def api_request(url, token, data=None, method="GET"):                    
        req = urllib.request.Request(url, method=method)                     
        req.add_header("Authorization", f"token {token}")                    
        req.add_header("Accept", "application/vnd.github.v3+json")           
        req.add_header("User-Agent", "Antigravity-ExpenseTracker-Pusher")    
                                                                             
        if data:                                                             
            req.add_header("Content-Type", "application/json")               
            json_data = json.dumps(data).encode("utf-8")                     
        else:                                                                
            json_data = None                                                 
                                                                             
        try:                                                                 
            with urllib.request.urlopen(req, data=json_data) as response:    
                return response.status, json.loads(response.read().          
  decode("utf-8"))                                                           
        except HTTPError as e:                                               
            error_msg = e.read().decode("utf-8")                             
            try:                                                             
                error_data = json.loads(error_msg)                           
                return e.code, error_data                                    
            except ValueError:                                               
                return e.code, {"message": error_msg}                        
        except Exception as e:                                               
            print(f"Connection error: {e}", file=sys.stderr)                 
            sys.exit(1)                                                      
                                                                             
    def main():                                                              
        print("======================================================")      
        print("   Push Project to GitHub (Git-less API Uploader)    ")       
        print("======================================================")      
                                                                             
        token = os.environ.get("GITHUB_TOKEN")                               
        if not token:                                                        
            print("To proceed, you need a GitHub Personal Access Token (PAT).
  ")                                                                         
            print("You can generate one here: https://github.                
  com/settings/tokens\n")                                                    
            try:                                                             
                token = input("Enter your GitHub Personal Access Token (PAT):
  ").strip()                                                                 
            except KeyboardInterrupt:                                        
                print("\nCancelled.")                                        
                sys.exit(1)                                                  
                                                                             
        if not token:                                                        
            print("Error: A token is required to authenticate with GitHub.", 
  file=sys.stderr)                                                           
            sys.exit(1)                                                      
                                                                             
        print("\nAuthenticating with GitHub...")                             
        status, user_data = api_request("https://api.github.com/user", token)
        if status != 200:                                                    
            print(f"Authentication failed (Status {status}): {user_data.     
  get('message', 'Unknown error')}", file=sys.stderr)                        
            sys.exit(1)                                                      
                                                                             
        username = user_data.get("login")                                    
        print(f"Successfully authenticated as: {username}")                  
                                                                             
        print(f"Creating repository '{REPO_NAME}' on GitHub...")             
        repo_payload = {                                                     
            "name": REPO_NAME,                                               
            "description": "Python CLI expense tracker app with a gorgeous   
  HTML dashboard.",                                                          
            "private": False,                                                
            "auto_init": False                                               
        }                                                                    
                                                                             
        status, repo_data = api_request("https://api.github.com/user/repos", 
  token, data=repo_payload, method="POST")                                   
        if status == 201:                                                    
            print(f"Repository '{REPO_NAME}' created successfully.")         
        elif status == 422 and "already exists" in str(repo_data):           
            print(f"Repository '{REPO_NAME}' already exists. We will push    
  updates to it.")                                                           
        else:                                                                
            print(f"Failed to create repository (Status {status}): {repo_data.
  get('message', 'Unknown error')}", file=sys.stderr)                        
            sys.exit(1)                                                      
                                                                             
        base_dir = os.path.dirname(os.path.abspath(__file__))                
        for filename in FILES_TO_PUSH:                                       
            filepath = os.path.join(base_dir, filename)                      
            if not os.path.exists(filepath):                                 
                print(f"Warning: File {filename} not found locally. Skipping.
  ")                                                                         
                continue                                                     
                                                                             
            print(f"Uploading {filename}...")                                
            with open(filepath, "rb") as f:                                  
                content = f.read()                                           
                encoded_content = base64.b64encode(content).decode("utf-8")  
                                                                             
            file_url = f"https://api.github.                                 
  com/repos/{username}/{REPO_NAME}/contents/{filename}"                      
            status, file_info = api_request(file_url, token)                 
                                                                             
            sha = None                                                       
            if status == 200:                                                
                sha = file_info.get("sha")                                   
                                                                             
            upload_payload = {                                               
                "message": f"Initial upload of {filename}" if not sha else   
  f"Update {filename}",                                                      
                "content": encoded_content,                                  
                "branch": "main"                                             
            }                                                                
            if sha:                                                          
                upload_payload["sha"] = sha                                  
                                                                             
            put_status, put_data = api_request(file_url, token,              
  data=upload_payload, method="PUT")                                         
            if put_status in (200, 201):                                     
                print(f"Successfully uploaded {filename}.")                  
            else:                                                            
                print(f"Failed to upload {filename} (Status {put_status}):   
  {put_data.get('message', 'Unknown error')}", file=sys.stderr)              
                                                                             
        print("\nDone! Your repository is available at:")                    
        print(f"https://github.com/{username}/{REPO_NAME}")                  
                                                                             
    if __name__ == "__main__":                                               
        main()
