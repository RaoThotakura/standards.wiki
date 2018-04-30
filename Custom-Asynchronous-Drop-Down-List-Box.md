There is a need to customize the default drop down list box because the HTML standard has limited options when it comes to events, support for nested elements and custom formatting. So a new custom list box is designed out of a more extensible unordered list coupled with custom anchor type links nested with each list item. The behavioral action layer can be isolated into a any kind of action designs that are better accessible. This note presents a new standard list box.

***
HTML
 <div class="ad-acct-title-module">
				<div class="page-control">
						<a href="javascript:void(0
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

***
CSS

.ad-acct-title-module {
  position: relative;
  width: 100%;
  height: auto;
  margin: 18px 0 13px 0;
  padding-left: 0;
}
.ad-acct-title-module .page-control {
  position: relative;
  display: block;
  width: auto;
  height: 100%;
  margin: 0;
  padding: 0;
  border: 2px solid #808B96;
  border-top: 1px solid #b6d1ea;
  border-left: 1px solid #b6d1ea;
  float: left;
  cursor: pointer;
}
.expander {
  font: 20px Verdana,Arial,Helvetica,sans-serif;
  color: #0404B4;
  font-weight: bold;
  border: 2px solid #21618C;
  border-top: 1px solid #b6d1ea;
  border-left: 1px solid #b6d1ea;
}
.ad-acct-title-module .page-drpdwn-box {
  position: relative;
  display: block;
  clear: both;
  width: 50%;
}
.ad-acct-title-module .page-drpdwn-box ul {
  width: 70%;
  float: right;
  border: 4px inset #808B96;
  border-top: 1px solid #b6d1ea;
  border-left: 1px solid #b6d1ea;
  overflow-x: scroll;
  height:200px;
}

ul li {
  word-wrap: break-word;
  width: 100%;
  clear: both;
  overflow: auto;
  float: right;
  text-align: right;
}

body, div, ul, ol, li, span, a {
  margin: 0;
  padding: 0;
  font: 15px Verdana,Arial,Helvetica,sans-serif;
  color: #333;
  list-style-type: none;
}
ul li a:hover { background-color: #A4A4A4;}
ul li.highlight { background-color: #76D7C4;}