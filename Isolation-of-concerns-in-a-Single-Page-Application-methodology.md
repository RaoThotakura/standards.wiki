# MVC Application Structure

This note clarifies the standard way of utilizing the client level model, view and controller in terms of what tasks are meant across each layer.

For a best use case scenario, a task is broken down into a data model which holds dynamic data that is exactly needed for a particular view module and nothing more than that. The data model associates the exact business view with its business data. This involves consuming a large data packet coming from a back end producer and then condensing it into a form that is sufficient for a view. This is done by mapping using filter or any other processing logic within the data model. The controller marries the data model data with the view model and exposes the view model properties onto the view. So that means controller does exactly what is meant to do and view as well. No processing logic would be permitted within the view and controller as well. That way the render time is improved in terms of performance. 

Here is a code sample that illustrates this concept.

#### CONTROLLER / VIEW MODEL

----
    "use strict";

    autoData.controller('clientController',['$rootScope','$scope','clientService','$filter','expanded_client', 
    function($rootScope,$scope,clientService,$filter,expanded_client) 
     {
	var ctrl = this;

	ctrl.vm = {
		clients:[],
		expanded: false,
		client:''
	};

	ctrl.setupclient = setupclient;

	init();

	function init() {

		ctrl.vm.expanded = expanded_client.value;
		var promise = clientService.populateData();
		promise.then(function(result) {
				ctrl.vm.clients = result.map;
		}),(function (reason) {
			console.log("error data " + reason);
		});
	};

	function setupclient(config) {
		$rootScope.clientConfig = config;
	};

    }]);

----

### SERVICE / MODEL

    "use strict";

     autoData.service('clientService',['$http','$q',function($http,$q) {

	var clientConfig = {};

	function populateData() {
		var options = {
			method: 'GET',
			url: "http://localhost:8080/examples/ServeJSON?pid=map&task=disp_client",
			headers: {'Content-Type':'application/json'},
			responseType:'json',
			cache:false,
			transformResponse: [function(data) {
					return data;
			}]
	};
	var context = {
		options: options
	};
	return context.deferred = angular.isDefined(context.deferred) || $q.defer(),$http(context.options).then(
		angular.bind(this.handleSuccess,context),angular.bind(this,handleFailure,context)), 
		context.deferred.promise;
	};
	function handleSuccess(context.response) {
		var result = response.data;
		transformSuccess(context,result);
	};
	function handleFailure(context,response) {
		var result = response.data;
		transformFailure(context.result);
	};
	function transformSuccess(context,result) {
		var modelled = [];
		modelled=result.CLIENTS;
		for (var i=0; i<modelled.length;i++) {
			modelled[i].clientid = modelled[i].clientid;
			modelled[i].clientname=modelled[i].clientname;
			modelled[i].seturl=modelled[i].seturl;
			modelled[i].addprojecturl=modelled[i]. addprojecturl;
			modelled[i].expandurl=modelled[i]. expandurl;
		}
		var resultObj = {
			status:result.status,
			map:modeled,
			data:void(),
			headers: result.headers
		};
		context.deferred.resolve(resultObj);
	};
	function transformFailure(deferred,result) {
		context.deferred.reject(result);
	};
	function setClientInfo(config) {
		clientConfig=config;
	};
	function getClientInfo() {
		return clientConfig;
	};

	return {
		populateData: populateData,
		setClientInfo: setClientInfo,
		getClientInfo: getClientInfo
	};
    }]);

----

### VIEW

----
    <section class="clients" ng-if="ctrl.vm.expanded">
		<header>
			<h3><strong>Clients for user:</strong></h3>
			<span class="addnew"><a href="" target="R" title="Add Client">Add Client</a></span>
		</header>
		<uib-accordion close-others="true">
			<div ng-repeat="client in ctrl.vm.clients">
				<span class="buttonrow left">
					<a href="" ng-click="ctrl.setupclient({ClientID:  
       client.clientid,ClientName:client.clientname,SetDef: true})" target="_self" title="Set {{client.clientid}} -  
        {{client.clientname}} as default.client">
						<span class="glyphicon glyphicon-flag"></span>
					</a>
				</span>
				<span class="buttonrow right">
					<uib-accordion-group>
						<uib-accordion-heading>
							<p class="actions">
								<a ui-sref="addproject_1_0({ClientID: 
      client.clientid,ClientName:client.clientname}) target="_self" title="Add project to client {{client.clientid}} - 
      {{client.clientname}}">
									<span class="glyphicon glyphicon-plus"></span>
								</a>
								<span class="spacer"></span>
								<a ui-sref="expandproject_1_0({ClientID: 
      client.clientid,ClientName:client.clientname}) target="_self" title="Expand to project">
									<span class="glyphicon glyphicon-expand"></span>
								</a>
								<span class="client">
									<strong> {{client.clientid}} - 
      {{client.clientname}}</strong>
								</span>
							</p>
						</uib-accordion-heading>
					</uib-accordion-group>
				</span>
			</div>
		</uib-accordion>
	</section>
----

### UI ROUTER

    "use strict";

    autoData.config(function routeConfig('$stateProvider,$urlRouterProvider) {
	$urlRouterProvider.otherwise('home');
	$stateProvider
		.state('expandclient_1_0':{
					url:'/expandclient',
					templateUrl: 'expand_client_view_1_0.html',
					controller: 'clientController',
					controllerAs:'ctrl',
					resolve: {
						expanded_client: function() { 
							return { value: true }; 
						}	
		})
		.state('setupclient': {
				parent:'expandclient_1_0',
				url:'/setupclient/:ClientID/:ClientName',
				templateUrl:'login_inside_1_0.html',
				controller: 'loginController',
				controllerAs: 'ctrl',
				resolve: {
					set_client: function() {
						return { value: true};
					},
					Client: ['$stateParams', function($stateParams) {
						return { 
							id: $stateParams.ClientID,
							value:$stateParams:ClientName
						};
					}],
					set_project: function() {
						return { value: false};
					},
					project: ['$stateParams', function($stateParams) {
						return { 
							id: $stateParams.projectID,
							value:$stateParams:projectName
						};
					}],
					set_study: function() {
						return { value: false};
					},
					study: ['$stateParams', function($stateParams) {
						return { 
							id: $stateParams.studyID,
							value:$stateParams:studyName
						};
					}]
				}
		})
               .state('expandproject_1_0': {
			parent:'expandclient_1_0',
			url:'/expandproject/:ClientID/:ClientName',				 
                        templateUrl:'expandproject_view_1_0.html',
			controller: 'projectController',
			controllerAs: 'ctrl',
			resolve: {
					expanded_project: function() {
						return { value: true };
					},
					Client: ['$stateParams', function($stateParams) {
						return { 
							id: $stateParams.ClientID,
							value:$stateParams:ClientName
						};
					}]
				}
		})
     });
----