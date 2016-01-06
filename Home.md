# Generic Partner Application

Generic Partner App is distribution of data between Ekstep(Genie) and it's partner(Akshara,Aser etc).

Generic Partner App will launch from Genie App and get back to Genie after completion of all process.

Generic Partner App will register one time after successful registration. It could be start session and send partner data to Genie Services.

In Generic Partner App, there is  one configuration file(config.json) where Partner can define their name and own set of rules like number of fields with description with their data types.

Here example of Config.json file
{
    "partnerName": "LME",
    "partnerId": "org.ekstep.partner.lme",
    "partnerPublicKey": "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAvgDm/lRk4ZU4ZUAaLRqXhzxGbRzSFOjOsIEgGAMYkh3+pULK/9evvOhI5X2afbnLLTo6h9MzjzWKio/G5jTH8YRS61ohBnhL8TKkVwXlU9GYnvOZimIoizPXimhNrVcAYvo4GNwrB9sxGFyNPup0CBCnyWifdhKOWGo5LGhNCP9ehmJJchPw23RN+VeF/fsW9WVJNTZFXy4WYbsM7YVGcQWYgCZX4eNqBcckP3aXaFTej1pPHfti2n+BLmudGK60lnZ4ePBidEi6WoPzpMrdMnwzkYOnQ8KBV0LKJr0vzqATzxGMC85fo1OUm+ZMobdl8SCLAzn5+2WFnNKyct1mtwIDAQAB",
    "sections": [
        //------------------Sectionfirstrepresentedby[
            
        ]--------------------[
            {
                "SectionHeading": "Employee Details",
                //Section1stheadingitwilldisplayonTop"instructions": {
                    "title": "Star(*) denotes Mandatory field.",
                    //ifAnyinstructionyouwanttogiveinsidepartucularsectionastitle"displayOrder": 2//displayOrderrepresentingpositionoffield,
                    itwillshowat2ndpositioninsidepartucularsection
                }
            },
            {
                "fieldName": "Email-Id",
                //It'sfieldNamewhichwilldisplayasLabel"fieldvalue": {
                    "fieldType": "Text",
                    "fieldInputType": "textEmailAddress",
                    //whereuserwillenteremaile.g.dhruvraj123@gmail.com"validation": {
                        "flag": false,
                        //falserepresentsdon'tvalidatefield"minimum": 8,
                        //Itrepresentsmimimum'8'charactershouldbe"maximum": 12//Itrepresentsmaximum'12'charactershouldbe
                    }
                },
                "fieldHint": "enter aplhabet character",
                //fieldHintasHelpwhatfieldInputTypeshouldbe"displayOrder": 1,
                //displayOrderrepresentingpositionoffield,
                itwillshowat1stpositioninsidefirstsection"fieldValues": [
                    
                ]
            },
            {
                "fieldName": "FirstName",
                //It'sfieldNamewhichwilldisplayasLabel"fieldvalue": {
                    "fieldType": "Text",
                    "fieldInputType": "text",
                    //whereuserwillenterFirstNamee.g.Dhruv"validation": {
                        "flag": true,
                        //truerepresentsvalidatefield"minimum": 3,
                        //Itrepresentsmimimum'3'charactershouldbe"maximum": 25//Itrepresentsmaximum'25'charactershouldbe
                    }
                },
                "fieldHint": "enter aplhabet character",
                "displayOrder": 13,
                "fieldValues": [
                    
                ]
            },
            {
                "fieldName": "Skills",
                //It'sfieldNamewhichwilldisplayasLabel"fieldvalue": {
                    "fieldType": "MultipleChoiceMore",
                    //MultipleChoiceMoremeansYoucanselectoneormoreoptions"fieldInputType": "None",
                    //fieldInputTypeNonemeanswhereuserhastoselectfromgivenoption"validation": {
                        "flag": true,
                        //truerepresentsvalidatefield"minimum": 1,
                        //Itrepresentsmimimum'1'fieldhastoselect"maximum": 0//Itrepresentsmaximum'0'meanshasnolimitations
                    }
                },
                "fieldHint": "You can select one or more options",
                "displayOrder": 5,
                "fieldValues": [
                    "Java",
                    "PHP",
                    "Android",
                    "SAP"
                ]//Itshowingtheoptionlistcorrespondingtofield
            },
            {
                "fieldName": "Gender",
                //It'sfieldNamewhichwilldisplayasLabel"fieldvalue": {
                    "fieldType": "MultipleChoiceSingle",
                    //MultipleChoiceSinglemeansYoucanselectonlyoneoption"fieldInputType": "None",
                    "validation": {
                        "flag": true,
                        //truerepresentsvalidatefield"minimum": 1,
                        //Itrepresentsmimimum'1'fieldhastoselect"maximum": 1//Itrepresentsmaximum'1'fieldhastoselect
                    }
                },
                "fieldHint": "You can select one option only",
                "displayOrder": 6,
                "fieldValues": [
                    "Male",
                    "Female"
                ]
            },
            {
                "fieldName": "Password",
                //It'sfieldNamewhichwilldisplayasLabel"fieldvalue": {
                    "fieldType": "Text",
                    "fieldInputType": "textPassword",
                    //textPasswordmeansitwillhidewhatuseriseneterede.g.********"validation": {
                        "flag": true,
                        //truerepresentsvalidatefield"minimum": 6,
                        //Itrepresentsmimimum'6'charactershouldbe"maximum": 10//Itrepresentsmaximum'10'charactershouldbe
                    }
                },
                "fieldHint": "enter password max 10 char",
                "displayOrder": 4,
                "fieldValues": [
                    
                ]
            },
            {
                "fieldName": "Joining Date",
                //It'sfieldNamewhichwilldisplayasLabel"fieldvalue": {
                    "fieldType": "Text",
                    "fieldInputType": "date",
                    //Userhastoselectdatefromcalander"validation": {
                        "flag": true,
                        //truerepresentsvalidatefield"minimum": 1,
                        //Itrepresentsmimimum'1'yearshouldbefromcurrentdate"maximum": 2//Itrepresentsmaximum'2'yearshouldbefromcurrentdate
                    }
                },
                "fieldHint": "select date from calander",
                "displayOrder": 3,
                "fieldValues": [
                    
                ]
            }
        ],
        //----------------------endofSectionFirst-------------------------------------------//----------------------SectionSecond-------------------------------------------[
            {
                "SectionHeading": "Address Details",
                //Section2ndheadingitwilldisplaybelowSectionFirst"instructions": {
                    "title": "",
                    //ifAnyinstructionyouwanttogiveinsidepartucularsectionastitle,
                    Herenoinstruction"displayOrder": 0//displayOrder'0'meansnotitle
                }
            },
            {
                "fieldName": "State",
                //It'sfieldNamewhichwilldisplayasLabel"fieldvalue": {
                    "fieldType": "DropDown",
                    //DropDownmeansYoucanselectonlyoneoption"fieldInputType": "None",
                    "validation": {
                        "flag": true,
                        //truerepresentsvalidatefield"minimum": 1,
                        //Itrepresentsmimimum'1'hastoselect"maximum": 1//Itrepresentsmaximum'1'hastoselect
                    }
                },
                "fieldHint": "please select one state",
                "displayOrder": 1,
                "fieldValues": [
                    "Karnataka",
                    "Tamilandu",
                    "Bihar"
                ]
            },
            {
                "fieldName": "Street Address",
                //It'sfieldNamewhichwilldisplayasLabel"fieldvalue": {
                    "fieldType": "TextComment",
                    "fieldInputType": "textMultiLine",
                    //textMultiLinemeansUsercanenterinputmorethanoneline"validation": {
                        "flag": true,
                        //truerepresentsvalidatefield"minimum": 1,
                        //Itrepresentsmimimum'1'lineshouldbe"maximum": 3//Itrepresentsmaximum'3'lineshouldbe
                    }
                },
                "fieldHint": "enter address",
                "displayOrder": 2,
                "fieldValues": [
                    
                ]
            }
        ],
        //----------------------endofSectionSecond----------------//------------------------Sectionthird----------------------------[
            {
                "SectionHeading": "",
                //Noheading"instructions": {
                    "title": "",
                    //Notitle"displayOrder": 0//Nodisplayingposition
                }
            },
            {
                "fieldName": "Age",
                //It'sfieldNamewhichwilldisplayasLabel"fieldvalue": {
                    "fieldType": "Text",
                    "fieldInputType": "number",
                    //whereusercanenterageasintegerlike12,
                    24,
                    35,
                    36etc"validation": {
                        "flag": true,
                        //truerepresentsvalidatefield"minimum": 3,
                        //Itrepresentsmimimum'3'yearsshouldbe"maximum": 10//Itrepresentsmaximum'10'yearsshouldbe
                    }
                },
                "fieldHint": "enter age in years only",
                "displayOrder": 1,
                "fieldValues": [
                    
                ]
            },
            {
                "fieldName": "Mobile Number",
                "fieldvalue": {
                    "fieldType": "Text",
                    "fieldInputType": "phone",
                    "validation": {
                        "flag": true,
                        "minimum": 10,
                        "maximum": 12
                    }
                },
                "fieldHint": "enter mobile number",
                "displayOrder": 2,
                "fieldValues": [
                    
                ]
            }
        ]
    ]
}