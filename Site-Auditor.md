<pre><b>Maximum Score: 45 points</b>                                                                                                                                                                    
                                                                                                                                                                                              
  The scoring is calculated in <font color="#EEEEEC">controllers/components/auditorcomponent.php</font> in the <font color="#EEEEEC">countReportPageScore()</font> method (lines 261-446).                                                              
                                                                                                                                                                                              
  <b>Score Breakdown by Factor:</b>                                                                                                                                                                  
  Now I understand the scoring system. Let me calculate the actual maximum score from the code:                                                                                               
  ┌───────────────────┬────────────┐                                                                                                                                                          
  │      Factor       │ Max Points │                                                                                                                                                          
  ├───────────────────┼────────────┤                                                                                                                                                          
  │ page_title        │ +2         │                                                                                                                                                          
  ├───────────────────┼────────────┤                                                                                                                                                          
  │ page_description  │ +2         │                                                                                                                                                          
  ├───────────────────┼────────────┤                                                                                                                                                          
  │ page_authority    │ +10        │                                                                                                                                                          
  ├───────────────────┼────────────┤                                                                                                                                                          
  │ google_backlinks  │ +3         │                                                                                                                                                          
  ├───────────────────┼────────────┤                                                                                                                                                          
  │ google_indexed    │ +2         │                                                                                                                                                          
  ├───────────────────┼────────────┤                                                                                                                                                          
  │ bing_indexed      │ +2         │                                                                                                                                                          
  ├───────────────────┼────────────┤                                                                                                                                                          
  │ ai_robot_allowed  │ +3         │                                                                                                                                                          
  ├───────────────────┼────────────┤                                                                                                                                                          
  │ mobile_friendly   │ +4         │                                                                                                                                                          
  ├───────────────────┼────────────┤                                                                                                                                                          
  │ https_secure      │ +3         │                                                                                                                                                          
  ├───────────────────┼────────────┤                                                                                                                                                          
  │ has_og_tags       │ +2         │                                                                                                                                                          
  ├───────────────────┼────────────┤                                                                                                                                                          
  │ has_twitter_cards │ +2         │                                                                                                                                                          
  ├───────────────────┼────────────┤                                                                                                                                                          
  │ blocked_by_robots │ +3         │                                                                                                                                                          
  ├───────────────────┼────────────┤                                                                                                                                                          
  │ TOTAL             │ 38         │                                                                                                                                                          
  └───────────────────┴────────────┘
                                                                                                                         
  <b>Important Notes:</b>                                                                                                                                                                            
                                                                                                                                                                                              
  1. <b>Page Authority</b> is the highest weighted factor at +10 points                                                                                                                              
  2. <b>Mobile Friendliness</b> is also heavily weighted at +4 points                                                                                                                                
  3. Penalties can reduce the score (e.g., broken links: -3, blocked by robots.txt: -5)                                                                                                       
  4. The <b>project score</b> is the average of all crawled page score</pre>