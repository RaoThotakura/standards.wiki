There is a need to customize the default drop down list box because the HTML standard has limited options when it comes to events, support for nested elements and custom formatting. So a new custom list box is designed out of a more extensible unordered list coupled with custom anchor type links nested with each list item. The behavioral action layer can be isolated into a any kind of action designs that are better accessible. This note presents a new standard list box.
`` <div class="ad-acct-title-module">
				<div class="page-control">
						<a href="javascript:void(0);">
              <span class="a11y-hidden">Select and change the account view </span>
              <span>Chase Rewards Visa Platinum Plus - 5352</span>
            </a><span class="expander">&xvee;</span>
				</div>
				<div class="page-drpdwn-box">
					<ul>
              <li>
                <a href="javascript:void(0)" rel="/url_to_hit">
                  
                  <span>Chase Cash Rewards Visa Signature - 0252</span>
                </a>
              </li>
              <li class="highlight">
                  <a href="javascript:void(0)" rel="/url_to_hit">
                    
                    <span id="single">Chase Cash Rewards Visa Signature - 0252</span>
                  </a>
              </li>
              <li>
                <a href="javascript:void(0)" rel="/url_to_hit">
                  
                  <span id="multi">Chase Cash Rewards Visa Signature - 0252 ; Chase Cash Rewards Visa Signature - 0252<br/>Chase Cash Rewards Visa Signature - 0252</span>
                </a>
              </li>
              <li class="highlight">
                  <a href="javascript:void(0)" rel="/url_to_hit">
                    
                    <span>Chase Cash Rewards Visa Signature - 0252</span>
                  </a>
              </li>  
              <li>
                  <a href="javascript:void(0)" rel="/url_to_hit">
                   
                    <span>Chase Cash Rewards Visa Signature - 0252</span>
                  </a>
                </li>
                <li class="highlight">
                    <a href="javascript:void(0)" rel="/url_to_hit">
                      
                      <span id="single">Chase Cash Rewards Visa Signature - 0252</span>
                    </a>
                </li>
                <li>
                  <a href="javascript:void(0)" rel="/url_to_hit">
                
                    <span id="multi">Chase Cash Rewards Visa Signature - 0252 ; Chase Cash Rewards Visa Signature - 0252<br/>Chase Cash Rewards Visa Signature - 0252</span>
                  </a>
                </li>
                <li class="highlight">
                    <a href="javascript:void(0)" rel="/url_to_hit">
                      
                      <span>Chase Cash Rewards Visa Signature - 0252</span>
                    </a>
                </li>               
					</ul>
				</div>	
			</div>  