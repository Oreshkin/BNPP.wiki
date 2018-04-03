<?xml version="1.0" encoding="UTF-8"?>
<config xmlns="http://web-harvest.sourceforge.net/schema/1.0/config"
	scriptlang="groovy">

	<required name="page_s3_location" />
	<required name="page_md5" />
	<required name="multipage_md5" />
	<required name="page_name" />

	<var-def name="ocrResult">
		<ocr profile="documentConversion" export-format="xml,html,txt"
			language="English">
			<ocr-image>
				<http url="${page_s3_location}" method="get" />
			</ocr-image>
		</ocr>
	</var-def>

	<var-def name="ocrXML">
		<script return="parsedXMLResult"><![CDATA[
			parsedXMLResult = new String(ocrResult.get(0).wrappedObject.results.get("xml"))
		]]></script>
	</var-def>

	<var-def name="ocrHTML">
		<script return="parsedHTMLResult"><![CDATA[
			parsedHTMLResult = new String(ocrResult.get(0).wrappedObject.results.get("html"))
		]]></script>
	</var-def>

	<var-def name="ocrTXT">
		<script return="parsedHTMLResult"><![CDATA[
			parsedHTMLResult = new String(ocrResult.get(0).wrappedObject.results.get("txt"))
		]]></script>
	</var-def>

	<var-def name="ocrXMLS3Link">
		<s3 bucket="bnpp">
			<s3-put path="${multipage_md5}/xml/${page_name}.xml" acl="PublicReadWrite"
				content-type="text/xml; charset=utf-8" content-disposition="inline">
				<var name="ocrXML" />
			</s3-put>
		</s3>
	</var-def>

	<var-def name="ocrHTMLS3Link">
		<s3 bucket="bnpp">
			<s3-put path="${multipage_md5}/html/${page_name}.html" acl="PublicReadWrite"
				content-type="text/html; charset=utf-8" content-disposition="inline">
				<var name="ocrHTML" />
			</s3-put>
		</s3>
	</var-def>

	<var-def name="ocrTXTS3Link">
		<s3 bucket="bnpp">
			<s3-put path="${multipage_md5}/txt/${page_name}.txt" acl="PublicReadWrite"
				content-type="text/plain; charset=utf-8" content-disposition="inline">
				<var name="ocrTXT" />
			</s3-put>
		</s3>
	</var-def>
	
	<!-- Cache ocr result -->
	<datastore name="OCR_cache">
		<template>
			INSERT INTO @this (page_md5, ocr_result_xml_link, ocr_result_html_link, ocr_result_txt_link) VALUES ('${page_md5}', '${ocrXMLS3Link}', '${ocrHTMLS3Link}', '${ocrTXTS3Link}');
		</template>
	</datastore>

	<export include-original-data="true">
		<!-- 
		<single-column name="ocr_result_xml" value="${ocrXML}" />
		<single-column name="ocr_result_html" value="${ocrHTML}" />
		<single-column name="ocr_result_txt" value="${ocrTXT}" />
		-->
		
		<single-column name="ocr_result_xml_link" value="${ocrXMLS3Link}" />
		<single-column name="ocr_result_html_link" value="${ocrHTMLS3Link}" />
		<single-column name="ocr_result_txt_link" value="${ocrTXTS3Link}" />
	</export>

</config>