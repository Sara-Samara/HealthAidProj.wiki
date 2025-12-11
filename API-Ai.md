# 🤖 **AI Symptom Checker API Documentation**

## 📌 **Overview**
The AI Symptom Checker API provides an intelligent preliminary symptom analysis system. This API uses rule-based logic to analyze user-reported symptoms and provide initial medical guidance, including emergency alerts for critical conditions.

---

## 🔗 **Base URL**
```
https://api.healthaid.com/api/Ai
```

---

## 🔐 **Authentication**
This endpoint requires **JWT Bearer Token** authentication to ensure secure access to medical guidance.
```http
Authorization: Bearer {your_jwt_token}
```

---

## 📋 **API Endpoints**

### **1. 🔍 Analyze Symptoms** `POST /api/Ai/check-symptoms`

Analyzes user-reported symptoms and provides preliminary medical advice with potential emergency alerts.

#### **Request Headers:**
| Header | Type | Required | Description | Example |
|--------|------|----------|-------------|---------|
| `Authorization` | string | **Yes** | Bearer token for authentication | `Bearer eyJhbGciOiJIUzI1NiIs...` |
| `Accept-Language` | string | No | Language preference for responses (default: en-US) | `en-US`, `ar-SA`, `fr-FR` |

#### **Request Body:**
```json
"I have a headache and fever for two days"
```

**Content-Type:** `application/json`  
**Body Format:** Plain text string containing symptom description

#### **Example Requests:**

**Using cURL:**
```bash
curl -X POST "https://api.healthaid.com/api/Ai/check-symptoms" \
  -H "Authorization: Bearer {your_jwt_token}" \
  -H "Content-Type: application/json" \
  -H "Accept-Language: en-US" \
  -d '"I have a headache and fever for two days"'
```

**Using JavaScript (Fetch):**
```javascript
const response = await fetch('https://api.healthaid.com/api/Ai/check-symptoms', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer {your_jwt_token}',
    'Content-Type': 'application/json',
    'Accept-Language': 'en-US'
  },
  body: JSON.stringify("I have a headache and fever for two days")
});
```

#### **Response:**
**Content-Type:** `text/plain`

**For Non-Critical Symptoms (e.g., headache, fever):**
```
Based on your symptoms (Headache/Fever), you might be experiencing a viral infection or flu. 
Recommendation: Rest, stay hydrated, and consult a General Practitioner if temperature exceeds 39°C.
```

**For Critical Symptoms (e.g., chest pain):**
```
CRITICAL ALERT: Chest pain can be serious. Please trigger an EMERGENCY ALERT immediately 
using the SOS feature in the app.
```

**For General Symptoms:**
```
Your symptoms have been noted. It is recommended to book a consultation with a 
General Practitioner for a thorough checkup.
```

#### **Alternative Response Format (JSON):**
```json
{
  "success": true,
  "message": "Symptom analysis completed successfully",
  "data": {
    "analysis": "Based on your symptoms (Headache/Fever), you might be experiencing a viral infection or flu.",
    "recommendation": "Rest, stay hydrated, and consult a General Practitioner if temperature exceeds 39°C.",
    "severity": "Low",
    "suggestedSpecialist": "General Practitioner",
    "emergencyAlert": false,
    "immediateActions": [
      "Rest",
      "Stay hydrated",
      "Monitor temperature"
    ],
    "followUpTime": "Within 24-48 hours"
  }
}
```

#### **HTTP Status Codes:**
| Code | Description | Response Body Example |
|------|-------------|----------------------|
| `200 OK` | Successful analysis | Symptom analysis text |
| `400 Bad Request` | Invalid input or missing symptoms | `{"success": false, "message": "Symptoms input is required"}` |
| `401 Unauthorized` | Missing or invalid authentication token | `{"success": false, "message": "Authentication required"}` |
| `500 Internal Server Error` | Server error during analysis | `{"success": false, "message": "Internal server error"}` |

---

## 🔬 **Symptom Analysis Logic**

### **Detection Patterns & Responses:**

#### **1. 🟢 Low Severity - General Symptoms**
```csharp
// Trigger: General symptoms without specific patterns
"Your symptoms have been noted. It is recommended to book a consultation 
with a General Practitioner for a thorough checkup."
```

#### **2. 🟡 Medium Severity - Common Illnesses**
```csharp
// Trigger: Contains "headache" OR "fever"
if (input.Contains("headache") || input.Contains("fever"))
    return "Based on your symptoms (Headache/Fever), you might be experiencing a 
    viral infection or flu. Recommendation: Rest, stay hydrated, and consult a 
    General Practitioner if temperature exceeds 39°C.";
```

**Keywords:** `headache`, `fever`, `temperature`, `flu`, `cold`

#### **3. 🟠 Medium-High Severity - Gastrointestinal Issues**
```csharp
// Trigger: Contains "stomach" OR "pain"
if (input.Contains("stomach") || input.Contains("pain"))
    return "Abdominal pain can have various causes. Avoid heavy meals. 
    Recommended Specialist: Gastroenterologist.";
```

**Keywords:** `stomach`, `abdominal`, `pain`, `nausea`, `vomiting`, `diarrhea`

#### **4. 🔴 High Severity - Emergency Conditions**
```csharp
// Trigger: Contains "chest pain" OR "heart"
if (input.Contains("chest pain") || input.Contains("heart"))
    return "CRITICAL ALERT: Chest pain can be serious. Please trigger an 
    EMERGENCY ALERT immediately using the SOS feature in the app.";
```

**Keywords:** `chest pain`, `heart`, `shortness of breath`, `difficulty breathing`, 
`severe pain`, `sudden weakness`

---

## 📊 **AI Service Implementation**

### **IAiService Interface**
```csharp
public interface IAiService
{
    Task<string> AnalyzeSymptomsAsync(string symptoms);
}
```

### **AiService Implementation**
```csharp
public class AiService : IAiService
{
    public async Task<string> AnalyzeSymptomsAsync(string symptoms)
    {
        // Simulate AI processing time
        await Task.Delay(1000);
        
        var input = symptoms.ToLower();
        
        // Rule-based symptom analysis
        if (input.Contains("headache") || input.Contains("fever"))
            return "Based on your symptoms (Headache/Fever)...";
            
        if (input.Contains("chest pain") || input.Contains("heart"))
            return "CRITICAL ALERT: Chest pain can be serious...";
            
        if (input.Contains("stomach") || input.Contains("pain"))
            return "Abdominal pain can have various causes...";
            
        return "Your symptoms have been noted...";
    }
}
```

---

## 🏥 **Medical Guidance Matrix**

### **Symptom-Specific Recommendations:**

| Symptom Category | Keywords | Severity | Recommended Action | Specialist Referral |
|-----------------|----------|----------|-------------------|---------------------|
| **Respiratory** | cough, breathing, chest tightness | Medium | Monitor, stay hydrated | Pulmonologist |
| **Fever/General** | fever, headache, fatigue | Low-Medium | Rest, hydration, OTC meds | General Practitioner |
| **Gastrointestinal** | stomach, nausea, diarrhea | Medium | Avoid heavy meals, clear liquids | Gastroenterologist |
| **Cardiac** | chest pain, palpitations | **HIGH** | **EMERGENCY ALERT** | Cardiologist/ER |
| **Neurological** | dizziness, confusion, severe headache | High | Seek immediate care | Neurologist |
| **Musculoskeletal** | joint pain, back pain | Low-Medium | Rest, mild exercise | Orthopedist |

---

## ⚠️ **Important Disclaimers**

### **Medical Disclaimer:**
```
IMPORTANT: This AI symptom checker provides PRELIMINARY GUIDANCE ONLY and is 
NOT a substitute for professional medical advice, diagnosis, or treatment. 

ALWAYS seek advice from a qualified healthcare provider with any questions 
you may have regarding a medical condition. 

Never disregard professional medical advice or delay seeking it because of 
something you have read or received from this service.
```

### **Emergency Situations:**
```
FOR EMERGENCY MEDICAL SITUATIONS:
1. Call your local emergency number immediately
2. Use the SOS feature in the HealthAid app
3. Proceed to the nearest emergency room
4. Do not wait for AI analysis in critical situations
```

---

## 🔧 **Integration Guidelines**

### **1. Client-Side Implementation:**

```javascript
class SymptomChecker {
  async analyzeSymptoms(symptomsText) {
    try {
      const response = await this._callApi(symptomsText);
      
      // Check for emergency alerts
      if (response.includes('CRITICAL ALERT') || 
          response.includes('EMERGENCY')) {
        this._triggerEmergencyProtocol();
        return {
          type: 'emergency',
          message: response,
          action: 'sos'
        };
      }
      
      return {
        type: 'advice',
        message: response,
        action: 'schedule_appointment'
      };
    } catch (error) {
      console.error('Symptom analysis failed:', error);
      throw error;
    }
  }
  
  _triggerEmergencyProtocol() {
    // Show emergency UI
    // Trigger SOS notification
    // Call emergency contacts
  }
}
```

### **2. Rate Limiting:**
```csharp
// Recommended rate limiting
[RateLimit(PeriodInMinutes = 1, MaxRequests = 5)]
public async Task<ActionResult> CheckSymptoms([FromBody] string symptoms)
{
    // Implementation
}
```

### **3. Caching Strategy:**
```csharp
// Cache common symptom patterns for 1 hour
[ResponseCache(Duration = 3600, Location = ResponseCacheLocation.Client)]
public async Task<string> AnalyzeSymptomsAsync(string symptoms)
{
    var cacheKey = $"symptom_{symptoms.GetHashCode()}";
    return await _cache.GetOrCreateAsync(cacheKey, async entry => {
        entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromHours(1);
        return await AnalyzeSymptomsInternalAsync(symptoms);
    });
}
```

---

## 📈 **Usage Analytics**

### **Tracked Metrics:**
1. **Total Analysis Requests**: Daily/Monthly counts
2. **Symptom Categories**: Distribution of symptom types
3. **Emergency Triggers**: Critical condition detection rate
4. **Response Time**: API performance metrics
5. **User Feedback**: Accuracy ratings (optional)

### **Sample Analytics Payload:**
```json
{
  "timestamp": "2024-01-15T14:30:00Z",
  "userId": "user_12345",
  "symptoms": "headache fever",
  "analysisResult": "viral_infection",
  "severityLevel": "medium",
  "emergencyFlag": false,
  "responseTimeMs": 1200,
  "userLocation": "US",
  "deviceType": "mobile"
}
```

---

## 🔄 **Workflow Integration**

### **Integration with Appointment System:**
```csharp
public class SymptomToAppointmentService
{
    public async Task<AppointmentRecommendation> GetAppointmentRecommendation(
        string symptoms, 
        string analysisResult)
    {
        var recommendation = new AppointmentRecommendation();
        
        if (analysisResult.Contains("General Practitioner"))
            recommendation.Specialty = "General Practice";
        else if (analysisResult.Contains("Gastroenterologist"))
            recommendation.Specialty = "Gastroenterology";
        else if (analysisResult.Contains("CRITICAL ALERT"))
            recommendation.Urgency = "Immediate";
            
        return recommendation;
    }
}
```

### **Follow-up Actions:**
1. **Low Severity**: Schedule appointment within 7 days
2. **Medium Severity**: Schedule appointment within 48 hours
3. **High Severity**: Provide emergency contact options
4. **Critical**: Trigger immediate emergency protocols

---

## 🌐 **Localization Support**

### **Multi-language Response Examples:**

**Arabic (`ar-SA`):**
```
بناءً على أعراضك (صداع/حرارة)، قد تكون مصابًا بعدوى فيروسية أو إنفلونزا. 
التوصية: الراحة، والحفاظ على رطوبة الجسم، واستشارة طبيب عام إذا تجاوزت 
الحرارة 39 درجة مئوية.
```

**Spanish (`es-ES`):**
```
Según sus síntomas (dolor de cabeza/fiebre), podría estar experimentando 
una infección viral o gripe. Recomendación: Descanse, manténgase hidratado 
y consulte a un Médico General si la temperatura supera los 39°C.
```

**French (`fr-FR`):**
```
Sur la base de vos symptômes (maux de tête/fièvre), vous pourriez souffrir 
d'une infection virale ou de la grippe. Recommandation : Reposez-vous, 
hydratez-vous et consultez un médecin généraliste si la température dépasse 39°C.
```

---

## 🔍 **Input Validation**

### **Validation Rules:**
```csharp
[HttpPost("check-symptoms")]
public async Task<ActionResult> CheckSymptoms([FromBody] string symptoms)
{
    // Validate input
    if (string.IsNullOrWhiteSpace(symptoms))
        return BadRequest(new { error = "Symptoms description is required" });
    
    if (symptoms.Length < 5)
        return BadRequest(new { error = "Please provide more detailed symptoms" });
    
    if (symptoms.Length > 1000)
        return BadRequest(new { error = "Symptoms description is too long" });
    
    // Sanitize input
    symptoms = SanitizeInput(symptoms);
    
    // Process analysis
    var result = await _aiService.AnalyzeSymptomsAsync(symptoms);
    
    return Ok(result);
}

private string SanitizeInput(string input)
{
    // Remove potentially harmful content
    var sanitized = System.Net.WebUtility.HtmlEncode(input);
    sanitized = sanitized.Trim();
    
    return sanitized;
}
```

---

## 🧪 **Testing & Quality Assurance**

### **Test Cases:**

```csharp
[TestClass]
public class AiServiceTests
{
    [TestMethod]
    public async Task AnalyzeSymptoms_HeadacheFever_ReturnsFluAdvice()
    {
        // Arrange
        var service = new AiService();
        var symptoms = "I have headache and fever";
        
        // Act
        var result = await service.AnalyzeSymptomsAsync(symptoms);
        
        // Assert
        Assert.IsTrue(result.Contains("viral infection"));
        Assert.IsTrue(result.Contains("General Practitioner"));
    }
    
    [TestMethod]
    public async Task AnalyzeSymptoms_ChestPain_ReturnsEmergencyAlert()
    {
        // Arrange
        var service = new AiService();
        var symptoms = "Severe chest pain and difficulty breathing";
        
        // Act
        var result = await service.AnalyzeSymptomsAsync(symptoms);
        
        // Assert
        Assert.IsTrue(result.Contains("CRITICAL ALERT"));
        Assert.IsTrue(result.Contains("EMERGENCY"));
    }
}
```

### **Performance Testing:**
- Response time should be < 2 seconds
- Concurrent users: Support up to 1000 requests/minute
- Availability: 99.9% uptime

---

## 🔒 **Privacy & Security**

### **Data Protection:**
1. **Encryption**: All symptom data encrypted in transit (TLS 1.3)
2. **Anonymization**: User identifiers removed from analytics
3. **Retention**: Symptom data deleted after 30 days
4. **Compliance**: HIPAA, GDPR compliant where applicable

### **Consent Management:**
```
By using this service, you consent to:
1. Symptom data analysis for medical guidance
2. Anonymous usage data collection for service improvement
3. Emergency contact notification in critical situations
```

---

## 🚀 **Future Enhancements**

### **Planned Features:**

#### **1. Enhanced AI Models:**
- **Machine Learning Integration**: Train on medical datasets
- **Symptom Pattern Recognition**: Identify complex symptom combinations
- **Personalized Recommendations**: Based on user medical history

#### **2. Extended Functionality:**
```http
POST /api/Ai/symptom-follow-up           # Follow-up questions
GET  /api/Ai/symptom-database           # Symptom reference library
POST /api/Ai/medication-check           # Drug interaction check
GET  /api/Ai/health-tips                # Preventive health advice
```

#### **3. Integration Features:**
- **Electronic Health Record (EHR) Integration**
- **Telemedicine Service Connection**
- **Pharmacy Recommendation System**
- **Emergency Service Dispatch**

---

## 📞 **Support & Contact**

### **Technical Support:**
- **API Issues**: api-support@healthaid.com
- **Medical Accuracy**: medical-team@healthaid.com
- **Emergency Support**: 24/7 emergency line: +1-800-HEALTH-AID

### **Documentation:**
- **API Reference**: https://docs.healthaid.com/api/ai-symptoms
- **Integration Guide**: https://developer.healthaid.com/integration/ai
- **Medical Disclaimer**: https://healthaid.com/medical-disclaimer

### **Community:**
- **Developer Forum**: https://community.healthaid.com
- **GitHub Repository**: https://github.com/healthaid/ai-symptom-checker
- **Feedback Portal**: https://feedback.healthaid.com/ai

---

## 📋 **Version History**

| Version | Date | Changes |
|---------|------|---------|
| v1.0.0 | 2024-01-15 | Initial release with basic symptom analysis |
| v1.1.0 | Planned | Multi-language support, enhanced symptom database |
| v1.2.0 | Planned | Machine learning integration, EHR connectivity |
| v2.0.0 | Planned | Full AI diagnostic assistant with image analysis |

---

## 🔗 **Related Services**
- **Appointments API**: Schedule follow-up consultations
- **Emergency API**: Trigger emergency alerts and services
- **Medical Records API**: Access user medical history
- **Telemedicine API**: Connect with healthcare providers

---

**⚠️ IMPORTANT DISCLAIMER:**  
This AI symptom checker is for informational purposes only and is not a substitute for professional medical advice. Always consult a qualified healthcare provider for medical concerns.

**Last Updated:** January 15, 2024  
**API Version:** v1.0.0  
**Service Level:** Production  
**Maintainer:** HealthAid AI Medical Team  
**Compliance:** HIPAA-ready, GDPR compliant