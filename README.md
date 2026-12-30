# toposoid-deduction-unit-whole-sentence-image-match-web
This is a WEB API that works as a microservice within the toposoid project.
Toposoid is a knowledge base construction platform.(see [Toposoid　Root Project](https://github.com/toposoid/toposoid.git))
This microservice performs inference by comparing images with a knowledge database, and handles cases where images are linked to entire sentences.

[![Test And Build](https://github.com/toposoid/toposoid-deduction-unit-whole-sentence-image-match-web/actions/workflows/action-main.yml/badge.svg)](https://github.com/toposoid/toposoid-deduction-unit-whole-sentence-image-match-web/actions/workflows/action-main.yml)


## Requirements
* Docker version 29.4.x, or late
* docker-compose version 5.1.x

## Recommended Environment For Standalone
* Required: at least 16GB of RAM
* Required: at least 40G of HDD(Total required Docker Image size)
* Please understand that since we are dealing with large models such as LLM, the Dockerfile size is large and the required machine SPEC is high.


## Setup For Standalone
```bssh
docker compose up
```
The first startup takes a long time until docker pull finishes.
## Usage
- Execute the following on the Docker host.
- **The following examples use the jq command, so please install it if you would like to try them out.**
```bash
# Please refer to the following for information on registering data to try deduction.
# ref. https://github.com/toposoid/toposoid-knowledge-register-web
#for example
TOKEN=$(docker exec -it $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-deduction-unit-whole-sentence-image-match-web/ {print $1}') bash -c "cd /app/toposoid-deduction-unit-whole-sentence-image-match-web && ./get_test_token.sh") && IMAGE_JSON=$(curl -X POST http://localhost:9024/upload   -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser","username":"guest","roleId":0,"csrfToken":"'$TOKEN'"}' -F "featureType=1"   -F "url=http://images.cocodataset.org/val2017/000000039769.jpg") && URL=$(echo "$IMAGE_JSON" | grep -o '"url": *"[^"]*"' | sed 's/"url": *"\([^"]*\)"/\1/') && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -d '{
    "premiseList": [],
    "premiseLogicRelation": [],
    "claimList": [
        {
            "sentence": "猫が２匹寝てます。",
            "lang": "ja_JP",
            "extentInfoJson": "{}",
            "isNegativeSentence": false,
            "knowledgeForImages":[{
                "id": "",
                "imageReference": {
                    "reference": {
                        "url": "'$URL'",
                        "surface": "",
                        "surfaceIndex": -1,
                        "isWholeSentence": true,
                        "originalUrlOrReference": "http://images.cocodataset.org/val2017/000000039769.jpg",
                        "metaInformations": []
                      },
                    "x": 0,
                    "y": 0,
                    "width": 0,
                    "height": 0
                }
            }],
            "knowledgeForTables": [],
            "knowledgeForDocument": {
              "id": "",
              "filename": "",
              "url": "",
              "titleOfTopPage": ""
            },
            "documentPageReference": {
              "pageNo": -1,
              "references": [],
              "tableOfContents": [],
              "headlines": []                
            }            
        }
    ],
    "claimLogicRelation": [
    ]
}' http://localhost:9002/registerForManual
```
```bash
# Preparation for Deduction
cat <<'EOT' > template.sh
TARGET_JSON=$(cat <<EOF
{
  "analyzedSentenceObjects": [
    {
      "nodeMap": {
        "5836cc90-c2d2-4bed-a442-712cb43d51bc-2": {
          "localContext": {
            "domains": {
              "寝る": "家庭・暮らし"
            },
            "categories": {
              "": ""
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "寝てます。",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "ねてます。",
            "normalizedNameYomi": "ねる",
            "parentId": -1,
            "isDenialWord": false,
            "normalizedName": "寝る",
            "currentId": 2,
            "morphemes": [
              "動詞,*,母音動詞,タ系連用テ形",
              "接尾辞,動詞性接尾辞,動詞性接尾辞ます型,基本形",
              "特殊,句点,*,*"
            ],
            "isMainSection": true,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "文末"
          },
          "propositionId": "235f6b55-63ea-4d20-9bf7-d047e4c6d285",
          "nodeId": "5836cc90-c2d2-4bed-a442-712cb43d51bc-2",
          "sentenceId": "5836cc90-c2d2-4bed-a442-712cb43d51bc"
        },
        "5836cc90-c2d2-4bed-a442-712cb43d51bc-1": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "２": "数量"
            },
            "rangeExpressions": {
              "２": {
                "prefix": "",
                "quantity": "2",
                "unit": "匹",
                "range": "2"
              }
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "２匹",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "にひき",
            "normalizedNameYomi": "にひき",
            "parentId": 2,
            "isDenialWord": false,
            "normalizedName": "２",
            "currentId": 1,
            "morphemes": [
              "名詞,数詞,*,*",
              "接尾辞,名詞性名詞助数辞,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "無格"
          },
          "propositionId": "235f6b55-63ea-4d20-9bf7-d047e4c6d285",
          "nodeId": "5836cc90-c2d2-4bed-a442-712cb43d51bc-1",
          "sentenceId": "5836cc90-c2d2-4bed-a442-712cb43d51bc"
        },
        "5836cc90-c2d2-4bed-a442-712cb43d51bc-0": {
          "localContext": {
            "domains": {
              "ペット": "家庭・暮らし"
            },
            "categories": {
              "ペット": "動物"
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "ペットが",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "ぺっとが",
            "normalizedNameYomi": "ぺっと",
            "parentId": 2,
            "isDenialWord": false,
            "normalizedName": "ペット",
            "currentId": 0,
            "morphemes": [
              "名詞,普通名詞,*,*",
              "助詞,格助詞,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "ガ格"
          },
          "propositionId": "235f6b55-63ea-4d20-9bf7-d047e4c6d285",
          "nodeId": "5836cc90-c2d2-4bed-a442-712cb43d51bc-0",
          "sentenceId": "5836cc90-c2d2-4bed-a442-712cb43d51bc"
        }
      },
      "edgeList": [
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "5836cc90-c2d2-4bed-a442-712cb43d51bc-2",
          "sourceId": "5836cc90-c2d2-4bed-a442-712cb43d51bc-1",
          "logicType": "-",
          "caseStr": "無格"
        },
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "5836cc90-c2d2-4bed-a442-712cb43d51bc-2",
          "sourceId": "5836cc90-c2d2-4bed-a442-712cb43d51bc-0",
          "logicType": "-",
          "caseStr": "ガ格"
        }
      ],
      "knowledgeBaseSemiGlobalNode": {
        "propositionId": "235f6b55-63ea-4d20-9bf7-d047e4c6d285",
        "localContextForFeature": {
          "lang": "ja_JP",
          "knowledgeFeatureReferences": [
            {
              "source": "http://images.cocodataset.org/val2017/000000039769.jpg",
              "url": "$URL",
              "featureInputType": 0,
              "propositionId": "235f6b55-63ea-4d20-9bf7-d047e4c6d285",
              "featureExtendedFields": {},
              "sentenceId": "5836cc90-c2d2-4bed-a442-712cb43d51bc",
              "featureId": "$FEATURE_ID",
              "featureType": 1
            }
          ]
        },
        "sentenceType": 1,
        "documentId": "5836cc90-c2d2-4bed-a442-712cb43d51bc",
        "sentenceId": "5836cc90-c2d2-4bed-a442-712cb43d51bc",
        "sentence": "ペットが２匹寝てます。"
      },
      "deductionResult": {
        "authenticityType": 0,
        "coveredPropositionEdges": $COVERED_EDGES,
        "evidenceKnowledgeList": [],
        "deductionPhaseType": 1
      }
    }
  ],
  "deductionConfiguration": {
    "actionModeType": 2,
    "llmModel": "",
    "llmModelHyperParameters": {},
    "maxTargetKnowledgeCount": 10
  }
}
EOF
)
EOT
```
```bash
# Deduction
TOKEN=$(docker exec -it $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-deduction-unit-whole-sentence-image-match-web/ {print $1}') bash -c "cd /app/toposoid-deduction-unit-whole-sentence-image-match-web && ./get_test_token.sh") && IMAGE_JSON=$(curl -X POST http://localhost:9024/upload   -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser","username":"guest","roleId":0,"csrfToken":"'$TOKEN'"}' -F "featureType=1"   -F "url=http://images.cocodataset.org/val2017/000000039769.jpg") && URL=$(echo "$IMAGE_JSON" | grep -o '"url": *"[^"]*"' | sed 's/"url": *"\([^"]*\)"/\1/') && FEATURE_ID=$(basename "$URL" .jpg) && DEDUCTION_OUTPUT=$(COVERED_EDGES="[]" && source template.sh && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -d "$TARGET_JSON" http://localhost:9103/execute) &&  COVERED_EDGES=$(echo $DEDUCTION_OUTPUT | jq '.. | .coveredPropositionEdges? // empty') && source template.sh && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' --data-binary @- <<< "$TARGET_JSON" http://localhost:9105/execute
```

## Output
```json
[
  {
    "propositionId": "235f6b55-63ea-4d20-9bf7-d047e4c6d285",
    "sentenceId": "5836cc90-c2d2-4bed-a442-712cb43d51bc",
    "coveredPropositionEdges": [
      {
        "sourceNode": {
          "terminalSurface": "２匹",
          "terminalId": "5836cc90-c2d2-4bed-a442-712cb43d51bc-1",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2b621-e665-72c6-8c69-d6d0ef93c965",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b621-e666-7466-9f8b-797ce9ad883a",
                "featureType": 0,
                "similarity": 0.8893436
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingSentenceMatch",
              "nodeId": "",
              "sentenceId": "01a2b621-e666-7466-9f8b-797ce9ad883a",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            },
            {
              "propositionId": "01a2b621-e665-72c6-8c69-d6d0ef93c965",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b621-e668-7042-8994-0288e8f48909",
                "featureType": 1,
                "similarity": 1.0000002
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingWholeSentenceImageMatch",
              "nodeId": "",
              "sentenceId": "01a2b621-e666-7466-9f8b-797ce9ad883a",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            }
          ]
        },
        "destinationNode": {
          "terminalSurface": "寝てます。",
          "terminalId": "5836cc90-c2d2-4bed-a442-712cb43d51bc-2",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2b621-e665-72c6-8c69-d6d0ef93c965",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b621-e666-7466-9f8b-797ce9ad883a",
                "featureType": 0,
                "similarity": 0.8893436
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingSentenceMatch",
              "nodeId": "",
              "sentenceId": "01a2b621-e666-7466-9f8b-797ce9ad883a",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            },
            {
              "propositionId": "01a2b621-e665-72c6-8c69-d6d0ef93c965",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b621-e668-7042-8994-0288e8f48909",
                "featureType": 1,
                "similarity": 1.0000002
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingWholeSentenceImageMatch",
              "nodeId": "",
              "sentenceId": "01a2b621-e666-7466-9f8b-797ce9ad883a",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            }
          ]
        }
      },
      {
        "sourceNode": {
          "terminalSurface": "ペットが",
          "terminalId": "5836cc90-c2d2-4bed-a442-712cb43d51bc-0",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2b621-e665-72c6-8c69-d6d0ef93c965",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b621-e666-7466-9f8b-797ce9ad883a",
                "featureType": 0,
                "similarity": 0.8893436
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingSentenceMatch",
              "nodeId": "",
              "sentenceId": "01a2b621-e666-7466-9f8b-797ce9ad883a",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            },
            {
              "propositionId": "01a2b621-e665-72c6-8c69-d6d0ef93c965",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b621-e668-7042-8994-0288e8f48909",
                "featureType": 1,
                "similarity": 1.0000002
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingWholeSentenceImageMatch",
              "nodeId": "",
              "sentenceId": "01a2b621-e666-7466-9f8b-797ce9ad883a",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            }
          ]
        },
        "destinationNode": {
          "terminalSurface": "寝てます。",
          "terminalId": "5836cc90-c2d2-4bed-a442-712cb43d51bc-2",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2b621-e665-72c6-8c69-d6d0ef93c965",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b621-e666-7466-9f8b-797ce9ad883a",
                "featureType": 0,
                "similarity": 0.8893436
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingSentenceMatch",
              "nodeId": "",
              "sentenceId": "01a2b621-e666-7466-9f8b-797ce9ad883a",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            },
            {
              "propositionId": "01a2b621-e665-72c6-8c69-d6d0ef93c965",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b621-e668-7042-8994-0288e8f48909",
                "featureType": 1,
                "similarity": 1.0000002
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingWholeSentenceImageMatch",
              "nodeId": "",
              "sentenceId": "01a2b621-e666-7466-9f8b-797ce9ad883a",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            }
          ]
        }
      }
    ]
  }
]
```

## For details on Input Json
see below.
* ref. https://github.com/toposoid/toposoid-deduction-admin-web?tab=readme-ov-file#json-details

# Note
* This microservice uses 9105 as the default port.
* If you want to run in a remote environment or a virtual environment, change PRIVATE_IP_ADDRESS in docker-compose.yml according to your environment.

## License
This program is offered under a commercial and under the AGPL license.
For commercial licensing, contact us at https://toposoid.com/contact.  For AGPL licensing, see below.

AGPL licensing:
This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.

## Author
* Makoto Kubodera([Linked Ideal LLC.](https://linked-ideal.com/))

Thank you!
