from zeep import Client

from zeep import Plugin

from zeep import xsd

from zeep.transports import Transport

from requests import Session

from zeep.plugins import HistoryPlugin

from requests_ntlm import HttpNtlmAuth

 

class RemoveWSA(Plugin):

    def egress(self, envelope, http_headers, operation, binding_options):

        env = envelope.find('{http://schemas.xmlsoap.org/soap/envelope/}Header') 

        for child in env:

            if child.tag.startswith('{http://www.w3.org/2005/08/addressing}'):

                env.remove(child)

        return envelope, http_headers

 

wsdl = 'http://10.141.10.22:82/MicrosoftDynamicsAXAif60/POSServices/xppservice.svc?wsdl'

session = Session()

 

session.auth = HttpNtlmAuth('nestorbird', 'N3st0rB1rd')

 

client = Client(wsdl,transport=Transport(session=session), plugins=[RemoveWSA()])

invent_service = client.bind('RoutingService', 'BasicHttpBinding_BTLPOSInventService')

 

callcontext_type = client.get_type('ns6:CallContext')

callcontext = callcontext_type(Company='CCL')
inventLocation_type = client.get_type('ns3:BTLAPIInventLocation')

inventLocation = inventLocation_type(InventSiteId='CCL', InventLocationId='SanGwann')
result = invent_service.getProduct(_soapheaders = [callcontext], _inventLocation = [inventLocation], _itemId = 'FMMFNT010')
print(result)


# from zeep import Client

# Define SOAP service URL
# wsdl_url = 'http://10.141.10.22:82/MicrosoftDynamicsAXAif60/POSServices/xppservice.svc?wsdl'

# Create a Zeep client
# client = Client(wsdl=wsdl_url)

# Call the getProduct method without specifying item ID
# result = client.service.getProduct()

# Print the response
# print(result)