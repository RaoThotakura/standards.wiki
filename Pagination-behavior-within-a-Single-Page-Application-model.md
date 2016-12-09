# Pagination behavior within a Single Page Application model

Pagination feature in a full page model is a challenge given the enormous amount of data that is served from a backend data provider. This can involve a multitude of server calls needed to repaint the UI along with maintaining existing format and behavior intact. How this can be simplified using a MVVM approach in a single page application setting is demonstrated here by considering KNOCKOUT MVVM Framework as a use case.

VIEW MODEL Implementation:

    AppViewModel = function (documents){
	var view_m = this;
	view_m.batchsize=15;
	view_m.batches = ko.observableArray([]);
	view_m.documents = ko.observableArray([]);
	for (var i=0; i < documents.length;i++)
		view_m.documents.push(documents[i]);
	for (var j=0; j < documents.length/view_m.batchsize; j++)
		view_m.batches.push(j);
	view_m.changes=ko.observableArray([]);
	view_m.documentstoshow = ko.observableArray([]);
	view_m.lowerbound=0;
	view_m.upperbound=15;
	view_m.pageactive=ko.observable();
	for (i=0; i < view_m.documents.slice(view_m.lowerbound,view_m.upperbound).length;i++) {	
		view_m.documentstoshow[i] = view_m.documents.slice(view_m.lowerbound,view_m.upperbound)[i];
		view_m.documentstoshow.push(view_m.documents.slice(view_m.lowerbound,view_m.upperbound)[i]);
	}
	
	view_m.nextbatch = function (data,event) {
		view_m.lowerbound+=view_m.batchsize;
		view_m.upperbound+=view_m.batchsize;
		view_m.documentstoshow.removeAll();		
		for (i=0; i < view_m.documents.slice(view_m.lowerbound,view_m.upperbound).length;i++) {	
			view_m.documentstoshow[i] = view_m.documents.slice(view_m.lowerbound,view_m.upperbound)[i];
			view_m.documentstoshow.push(view_m.documents.slice(view_m.lowerbound,view_m.upperbound)[i]);
		}	
		view_m.pageactive(event.target);
	};
	
	view_m.previous = function(data,event) {
		view_m.lowerbound-=view_m.batchsize;
		view_m.upperbound-=view_m.batchsize;
		view_m.documentstoshow.removeAll();
		for (i=0; i < view_m.documents.slice(view_m.lowerbound,view_m.upperbound).length;i++) {	
			view_m.documentstoshow[i] = view_m.documents.slice(view_m.lowerbound,view_m.upperbound)[i];
			view_m.documentstoshow.push(view_m.documents.slice(view_m.lowerbound,view_m.upperbound)[i]);
		}
		view_m.pageactive(event.target);
	};

	view_m.jumptopage = function(page,event){		
		view_m.pageactive(event.target);		
		var pagebefore = page--;
		view_m.lowerbound = pagebefore * view_m.batchsize;
		view_m.upperbound = lowerbound + view_m.batchsize;
		view_m.documentstoshow.removeAll();
		for (i=0; i < view_m.documents.slice(view_m.lowerbound,view_m.upperbound).length;i++) {	
			view_m.documentstoshow[i] = view_m.documents.slice(view_m.lowerbound,view_m.upperbound)[i];
			view_m.documentstoshow.push(view_m.documents.slice(view_m.lowerbound,view_m.upperbound)[i]);
		}	
	};	
    }

     /**custom bindings and their handlers*/
    
     ko.bindingHandlers.pageclicked= {
	
	update: function(element,valueAccessor) {	
		var value = valueAccessor();
		var valueUW = ko.unwrap(value);
		element.style.fontSize="15px";
		element.style.color="blue";
		if (valueUW == element) {
			element.style.fontSize="35px";
			element.style.color="red";
		}
	}
     };
     ko.applyBindings(AppViewModel (documents));

VIEW Implementation

    <!DOCTYPE html>
    <html>
	<head>
		<title>First KO application</title>
		<style type="text/css">
			thead { font-size: 17px; color: red; }
			tbody { font-size: 15px; color: blue; }
			.buttonrow { position: relative; width: 100%; float: left;  overflow: hidden;}
			.buttongroup {   width: auto; text-align: center; margin: 5px 0 5px 0; padding:5px 0 5px 0; }
			.buttongroup .static { color:green; font-weight: bold; }
			.buttongroup div { display: inline; margin: 5px; padding:5px; }
		</style>
	</head>
	<body>
		<h1>First KO application</h1>
		<table border="1" cellpadding="2" cellspacing="2">
			<thead>
				<tr>
					<th>description</th>
					<th>status</th>
					<th>status date time</th>
					<th>stock</th>
					<th>category</th>
					<th>location code</th>
					<th>user</th>
					<th>received date time</th>
					<th>due date</th>
					<th>sent date</th>
				</tr>
			</thead>
			<tbody data-bind="foreach: documentstoshow">
				<tr>
					<td data-bind="text: description"></td>
					<td data-bind="text: status"></td>
					<td data-bind="text: statusdatetime"></td>
					<td data-bind="text: stock"></td>
					<td data-bind="text: category"></td>
					<td data-bind="text: locationcode"></td>
					<td data-bind="text: user"></td>
					<td data-bind="text: recddatetime"></td>
					<td data-bind="text: duedate"></td>
					<td data-bind="text: sentdate"></td>
				</tr>
			</tbody>	
		</table>
		<div class="buttonrow">
			<div class="buttongroup">
				<button type="button"  data-bind="click: previous.bind(this)" class="static">
					<span data-bind="pageclicked: pageactive">&laquo;</span>
				</button>
				<div  data-bind="foreach: { data: batches, as: 'batch' }" >
					<span>
						<button type="button" data-bind="click: jumptopage.bind(batch)">
							<span data-bind="text: batch, pageclicked: pageactive"></span>
						</button>
					</span>
				</div>
				<button type="button" data-bind="click: nextbatch.bind(this)" class="static">
					<span data-bind="pageclicked: pageactive">&raquo;</span>
				</button>
			</div>
		</div>
		<script type='text/javascript' src="knockout-3.0.0.js"></script>
		<script type='text/javascript' src="lsrm.json"></script>
		<script type='text/javascript' src="documenttracking1.0.js"></script>
	</body>
   </html>