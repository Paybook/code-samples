Filtro de transacciones CFDI
===================


Obtener el total de las facturas
=====
https://opendata-api.syncfy.com/v1/attachments/count?api_key={API_KEY}&id_user={ID_USER}&id_credential={ID_CREDENTIAL}&dt_refresh_from={DT_REFRESH_FROM}

Obtener el arreglo en formato JSON
=====
https://opendata-api.syncfy.com/v1/attachments/json?api_key={API_KEY}&id_user={ID_USER}&id_credential={ID_CREDENTIAL}&dt_refresh_from={DT_REFRESH_FROM}

Parámetros
=====
 - API_KEY : API KEY del desarrollador 
 - ID_USER : ID de la empresa con la que se desea trabajar 
 - ID_CREDENTIAL : ID de la credencial del SAT 
 - DT_REFRESH_FROM : Fecha de la última descarga 
 - SKIP : Número donde comenzará el paginado, debe de empezar en 0.
 - LIMIT : Tamaño de la página

Resultado
=====
```json


{
	"rid": "cb036508-0f44-43dd-9d69-fbd4baf27d89",
	"code": 200,
	"errors": null,
	"status": true,
	"message": null,
	"response": [
		{
			"id_attachment": "5716ed5123428393108b4587",
			"id_user": "585051220b212a90058b78a3",
			"id_external": null,
			"file": "00000000000040008000000000000001.xml",
			"json": {
				"CFDI:COMPROBANTE": {
					"LUGAREXPEDICION": "Ciudad de Mexico",
					"MONEDA": "MXN",
					"TIPOCAMBIO": "1.00",
					"CERTIFICADO": "<CERTIFICADO>",
					"DESCUENTO": "0",
					"FECHA": "2014-09-23T13:19:00",
					"FOLIO": "cfdi1411496374309",
					"FORMADEPAGO": "Pago en una sola exhibici?n",
					"METODODEPAGO": "efectivo",
					"NOCERTIFICADO": "00000000000000000000",
					"SELLO": "<SELLO>",
					"SUBTOTAL": "1.000000",
					"TIPODECOMPROBANTE": "ingreso",
					"TOTAL": "1.000000",
					"VERSION": "3.2",
					"XMLNS:CFDI": "http://www.sat.gob.mx/cfd/3",
					"XMLNS:XSI": "http://www.w3.org/2001/XMLSchema-instance",
					"XSI:SCHEMALOCATION": "http://www.sat.gob.mx/cfd/3 http://www.sat.gob.mx/sitio_internet/cfd/3/cfdv32.xsd",
					"CFDI:EMISOR": {
						"NOMBRE": "ESCUELA KEMPER URGATE",
						"RFC": "EKU9003173C9",
						"CFDI:DOMICILIOFISCAL": {
							"CALLE": "Calle Ejemplo",
							"CODIGOPOSTAL": "06000",
							"COLONIA": "Centro",
							"ESTADO": "Ciudad de Mexico",
							"LOCALIDAD": "Ciudad de Mexico",
							"MUNICIPIO": "Cuauhtemoc",
							"NOEXTERIOR": "100",
							"PAIS": "M?xico"
						},
						"CFDI:EXPEDIDOEN": {
							"CALLE": "Calle Ejemplo",
							"CODIGOPOSTAL": "06000",
							"COLONIA": "Centro",
							"ESTADO": "Ciudad de Mexico",
							"LOCALIDAD": "Ciudad de Mexico",
							"MUNICIPIO": "Cuauhtemoc",
							"NOEXTERIOR": "100",
							"PAIS": "M?xico"
						},
						"CFDI:REGIMENFISCAL": {
							"REGIMEN": "Personas F?sicas: R?gimen de Incorporaci?n Fiscal"
						}
					},
					"CFDI:RECEPTOR": {
						"NOMBRE": "INDUSTRIA ILUMINADORA DE ALMACENES",
						"RFC": "IIA040805DZ4",
						"CFDI:DOMICILIO": {
							"CALLE": "Calle Ejemplo",
							"CODIGOPOSTAL": "06000",
							"COLONIA": "Centro",
							"ESTADO": "Ciudad de Mexico",
							"MUNICIPIO": "Cuauhtemoc",
							"NOEXTERIOR": "100",
							"PAIS": "M?xico"
						}
					},
					"CFDI:CONCEPTOS": {
						"CFDI:CONCEPTO": {
							"CANTIDAD": "1",
							"DESCRIPCION": "Prueba",
							"IMPORTE": "1.000000",
							"UNIDAD": "0",
							"VALORUNITARIO": "1.000000"
						}
					},
					"CFDI:IMPUESTOS": {
						"TOTALIMPUESTOSRETENIDOS": "0.000000",
						"TOTALIMPUESTOSTRASLADADOS": "0.000000"
					},
					"CFDI:COMPLEMENTO": {
						"TFD:TIMBREFISCALDIGITAL": {
							"FECHATIMBRADO": "2014-09-23T13:19:50",
							"UUID": "00000000-0000-4000-8000-000000000001",
							"NOCERTIFICADOSAT": "00001000000203220518",
							"SELLOCFD": "<SELLO>",
							"SELLOSAT": "<SELLO>",
							"VERSION": "1.0",
							"XMLNS:TFD": "http://www.sat.gob.mx/TimbreFiscalDigital",
							"XSI:SCHEMALOCATION": "http://www.sat.gob.mx/TimbreFiscalDigital http://www.sat.gob.mx/TimbreFiscalDigital/TimbreFiscalDigital.xsd"
						}
					}
				}
			}
		}
	]
}
```

