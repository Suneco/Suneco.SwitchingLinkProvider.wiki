# Link manager switcher
In Sitecore you can only select one link manager. This manager will manage all links for the Sitecore instance. When having multiple different websites on one Sitecore instance there could be a need for a custom link manager per website.

With the link manager switcher it’s possible for a specific website to switch to a custom link manager that handles the links for that website.

Here is the foundation include file for the link manager switcher.

		<configuration xmlns:patch="http://www.sitecore.net/xmlconfig/">
		  <sitecore>
			<settings></settings>
			<linkManager>
			  <patch:attribute name="defaultProvider">switcher</patch:attribute>
			  <providers>
				<add name="default" type="Sitecore.Links.LinkProvider, Sitecore.Kernel"
					addAspxExtension="false"
					alwaysIncludeServerUrl="false"
					encodeNames="true"
					languageEmbedding="asneeded"
					languageLocation="filePath"
					lowercaseUrls="false"
					shortenUrls="true"
					useDisplayName="false" />
				<add name="switcher" type="Sdp.Foundation.Providers.SwitchingLinkProvider, Sdp.Foundation" mappings="switchingProviders/linkmanager" />
			  </providers>
			</linkManager>

			<switchingProviders>
			  <linkmanager>
				<provider providerName="default" sitename="*" />
			  </linkmanager>
			</switchingProviders>
		  </sitecore>

		</configuration>

As you can see, we added a new provider called “Switcher” and this switcher is using the mappings from switchingProvider/linkmanager. 

The switching provider is set as de defaultProvider for the Sitecore instance.

<add name="switcher" type="Sdp.Foundation.Providers.SwitchingLinkProvider, Sdp.Foundation" mappings="switchingProviders/linkmanager" />

A “default” provider is added with the default linkprovider settings (attributes).

<add name="default" type="Sitecore.Links.LinkProvider, Sitecore.Kernel"
addAspxExtension="false"
        alwaysIncludeServerUrl="false"
        encodeNames="true"
        languageEmbedding="asneeded"
        languageLocation="filePath"
        lowercaseUrls="false"
        shortenUrls="true"
        useDisplayName="false" />

For the switcher to work correctly we must tell him what to do.

<switchingProviders>
  <linkmanager>
    <provider providerName="default" sitename="*" />
  </linkmanager>
</switchingProviders>

With the setting above we instruct the switcher to switch to the default provider for all (*) the websites (sitenames). So when you want to use a custom link manager you have to place your setting before the default one. See the example below for the xflow website.

		<configuration xmlns:patch="http://www.sitecore.net/xmlconfig/" xmlns:x="http://www.sitecore.net/xmlconfig/">
		  <sitecore>
			<linkManager>
			  <providers>
				
				<add name="pentair" 
					 type="Pdp.Pentair.Foundation.Providers.PentairLinkProvider, 
						   Pdp.Pentair.Foundation"
					 addAspxExtension="false" 
					 alwaysIncludeServerUrl="true" 
					 encodeNames="true" 
					 languageEmbedding="never"
					 languageLocation="filePath" 
					 lowercaseUrls="true" 
					 shortenUrls="false" 
					 useDisplayName="false" />
				
			  </providers>
			</linkManager>
		   
			<switchingProviders>
			  <linkmanager>
				<provider providerName="pentair" 
			   sitename="xflow" 
						  patch:before="provider[@providerName='default']"/>
			  </linkmanager>
			</switchingProviders>

		  </sitecore>
		</configuration>

As you can see in het settings, we added a new provider with the name “Pentair”. For the attribute “type” we selected are own custom PentairLinkProvider. It is also possible to select the standard Sitecore Linkprovider and only change the link attribute settings.

In the mappings settings (switchingProviders/linkmanager) we added a new provider mapping. 

    <provider providerName="pentair" sitename="xflow" patch:before="provider[@providerName='default']"/>

As you can see when a page of the xflow website is requested, the switcher will switch to the Pentair Linkprovider.
