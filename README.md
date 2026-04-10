? DBC-POF ? Semantic Firewall (Proof of Concept)                                                                                                             
                                                            
  Maka Security Solutions                                                                                                                                    
                                                                                                                                                             
  A schema contract enforcement system that controls what facts data producers are allowed to emit. Built for multi-collaborator repositories where          
  vocabulary discipline must be enforced at both development time and runtime.
                                                                                                                                                             
  ---                                                       
  What it does
              
  - Defines a per-sensor allowlist of permitted fact keys in registry.yaml
  - Blocks any fact key containing interpretive language (risk, fail, compliance) at commit time                                                             
  - Blocks any undeclared fact from being emitted at runtime                                                                                                 
  - Detects registry tampering between validation and runtime via SHA-256 seal                                                                               
  - Produces a structured, timestamped audit log of every emission decision                                                                                  
                                                                                                                                                             
  ---                                                                                                                                                        
  Enforcement layers                                                                                                                                         
                                                            
  ???????????????????????????????????????????????????????????????????????????????????????????????
  ?      Layer      ?         When         ?                     Mechanism                      ?
  ???????????????????????????????????????????????????????????????????????????????????????????????
  ? make seal       ? Local, before commit ? Validator (schema + Aho-Corasick + Levenshtein)    ?
  ???????????????????????????????????????????????????????????????????????????????????????????????
  ? Pre-commit hook ? On git commit        ? Blocks commit if registry is dirty                 ?                                                            
  ???????????????????????????????????????????????????????????????????????????????????????????????                                                            
  ? GitHub Actions  ? On push / PR         ? Full harness must pass before merge                ?                                                            
  ???????????????????????????????????????????????????????????????????????????????????????????????                                                            
  ? Runtime         ? Every emit() call    ? Bloom filter + exact set + SHA-256 integrity check ?
  ???????????????????????????????????????????????????????????????????????????????????????????????                                                            
                                                            
  ---                                                                                                                                                        
  Setup                                                     

  pip install -r requirements.txt
  make install-hooks                                                                                                                                         
   
  ---                                                                                                                                                        
  Usage                                                     
       
  Validate the registry and write the seal:
  make seal                                                                                                                                                  
   
  Run the full test harness:                                                                                                                                 
  make test                                                 

  Full CI pipeline locally:
  make ci

  ---
  Adding a new sensor or fact
                             
  1. Edit registry.yaml
  2. make seal                                                                                                                                               
  3. git add registry.yaml .registry.sha256
  4. git commit ? pre-commit hook validates automatically                                                                                                    
  5. Open PR ? CI runs the full harness and verifies the seal
                                                                                                                                                             
  ---                                                       
  Project structure                                                                                                                                          
                                                            
  registry.yaml               Sensor contract (source of truth)
  registry.schema.json        JSON Schema structural contract                                                                                                
  .registry.sha256            Validator-approved seal (commit this)                                                                                          
  validator.py                Static analysis ? 3 phases                                                                                                     
  firewall.py                 Runtime enforcement gate                                                                                                       
  logger.py                   Structured JSON audit logger                                                                                                   
  sensor.py                   Base sensor class                                                                                                              
  audit_source.py             Audit-domain subclass                                                                                                          
  algorithms.py               Aho-Corasick, Bloom filter, Levenshtein                                                                                        
  harness.py                  Scenario test harness                                                                                                          
  test_scenario.py            Scenario declarations                                                                                                          
  test_fixtures/              Invalid registry fixtures for testing
  hooks/pre-commit            Git pre-commit hook                                                                                                            
  .github/workflows/          GitHub Actions CI pipeline                                                                                                     
  Makefile                    Local command interface                                                                                                        
  docs/SYS_DESIGN.md          System design specification                                                                                                    
                                                            
  ---                                                                                                                                                        
  Algorithms                                                
                                                                                                                                                             
  - Aho-Corasick ? multi-pattern forbidden word scan in O(n) regardless of pattern count
  - Levenshtein distance ? catches near-miss evasions (r1sk_score ? flagged as ? risk)                                                                       
  - Bloom filter ? probabilistic pre-screen on allowlist lookups at runtime                                                                                  
                                                                                                                                                             
  ---                                                                                                                                                        
  Logs                                                                                                                                                       
                                                            
  Every emission decision is written to logs/firewall.log as a JSON line with timestamp, node ID, sensor name, event type, and full context. Logs are
  excluded from version control.                                                                                                                             
   
