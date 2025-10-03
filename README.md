# Sample-Fintech-App-made-by-Claude
Sample Fintech App made by Claude

Sample Fintech App made by Claude
// Main Application Class
package com.fintech.ai;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.scheduling.annotation.EnableScheduling;

@SpringBootApplication
@EnableScheduling
public class AiFintechApplication {
    public static void main(String[] args) {
        SpringApplication.run(AiFintechApplication.class, args);
    }
}

// =================================================================================
// Domain Models
// =================================================================================

package com.fintech.ai.model;

import jakarta.persistence.*;
import lombok.Data;
import java.math.BigDecimal;
import java.time.LocalDateTime;

@Entity
@Table(name = "transactions")
@Data
public class Transaction {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String userId;
    private BigDecimal amount;
    private String category;
    private String merchant;
    private String description;
    private LocalDateTime transactionDate;
    private String type; // DEBIT or CREDIT
    
    @Column(name = "created_at")
    private LocalDateTime createdAt = LocalDateTime.now();
}

@Data
public class SpendingAnalytics {
    private String period;
    private BigDecimal totalSpent;
    private BigDecimal averageTransaction;
    private Map<String, BigDecimal> categoryBreakdown;
    private List<String> topMerchants;
    private String aiInsight;
    private List<String> recommendations;
}

@Data
public class FinancialGoal {
    private Long id;
    private String userId;
    private String goalName;
    private BigDecimal targetAmount;
    private BigDecimal currentAmount;
    private LocalDateTime deadline;
    private String status;
}

// =================================================================================
// Repository Layer
// =================================================================================

package com.fintech.ai.repository;

import com.fintech.ai.model.Transaction;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.stereotype.Repository;
import java.time.LocalDateTime;
import java.util.List;

@Repository
public interface TransactionRepository extends JpaRepository<Transaction, Long> {
    
    List<Transaction> findByUserIdAndTransactionDateBetween(
        String userId, LocalDateTime start, LocalDateTime end);
    
    @Query("SELECT t.category, SUM(t.amount) FROM Transaction t " +
           "WHERE t.userId = ?1 AND t.transactionDate BETWEEN ?2 AND ?3 " +
           "GROUP BY t.category")
    List<Object[]> getCategorySpending(String userId, LocalDateTime start, LocalDateTime end);
    
    @Query("SELECT t FROM Transaction t WHERE t.userId = ?1 " +
           "ORDER BY t.transactionDate DESC")
    List<Transaction> findRecentTransactions(String userId);
}

// =================================================================================
// AI Agent Service using LangChain4j
// =================================================================================

package com.fintech.ai.service;

import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import dev.langchain4j.service.V;

public interface SpendingAnalysisAgent {
    
    @SystemMessage("""
        You are a financial advisor AI assistant specializing in spending analytics.
        Analyze user spending patterns and provide actionable insights.
        Be concise, data-driven, and focus on practical recommendations.
        """)
    String analyzeSpendingPattern(
        @UserMessage("Analyze this spending data: {{data}}") String spendingData);
    
    String generateBudgetRecommendations(
        @UserMessage("Based on monthly income {{income}} and spending {{spending}}, " +
                    "provide budget recommendations") 
        String income, String spending);
    
    String detectAnomalies(
        @UserMessage("Review these transactions and identify any unusual patterns: {{transactions}}")
        String transactions);
    
    String predictFutureSpending(
        @UserMessage("Based on historical data {{history}}, predict next month's spending")
        String history);
}

// =================================================================================
// AI Service Implementation
// =================================================================================

package com.fintech.ai.service;

import com.fintech.ai.model.*;
import com.fintech.ai.repository.TransactionRepository;
import dev.langchain4j.model.chat.ChatLanguageModel;
import dev.langchain4j.model.openai.OpenAiChatModel;
import dev.langchain4j.service.AiServices;
import lombok.RequiredArgsConstructor;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;
import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.*;
import java.util.stream.Collectors;

@Service
@RequiredArgsConstructor
public class AIAnalyticsService {
    
    private final TransactionRepository transactionRepository;
    
    @Value("${openai.api.key}")
    private String openAiApiKey;
    
    private SpendingAnalysisAgent agent;
    
    @PostConstruct
    public void init() {
        ChatLanguageModel model = OpenAiChatModel.builder()
            .apiKey(openAiApiKey)
            .modelName("gpt-4")
            .temperature(0.7)
            .build();
            
        agent = AiServices.create(SpendingAnalysisAgent.class, model);
    }
    
    public SpendingAnalytics generateRealTimeAnalytics(String userId, String period) {
        LocalDateTime end = LocalDateTime.now();
        LocalDateTime start = calculateStartDate(period, end);
        
        List<Transaction> transactions = transactionRepository
            .findByUserIdAndTransactionDateBetween(userId, start, end);
        
        SpendingAnalytics analytics = new SpendingAnalytics();
        analytics.setPeriod(period);
        
        // Calculate metrics
        BigDecimal total = transactions.stream()
            .filter(t -> "DEBIT".equals(t.getType()))
            .map(Transaction::getAmount)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
        analytics.setTotalSpent(total);
        
        BigDecimal average = transactions.isEmpty() ? BigDecimal.ZERO :
            total.divide(BigDecimal.valueOf(transactions.size()), 2, RoundingMode.HALF_UP);
        analytics.setAverageTransaction(average);
        
        // Category breakdown
        Map<String, BigDecimal> categoryBreakdown = transactions.stream()
            .filter(t -> "DEBIT".equals(t.getType()))
            .collect(Collectors.groupingBy(
                Transaction::getCategory,
                Collectors.reducing(BigDecimal.ZERO, 
                    Transaction::getAmount, 
                    BigDecimal::add)));
        analytics.setCategoryBreakdown(categoryBreakdown);
        
        // Top merchants
        List<String> topMerchants = transactions.stream()
            .collect(Collectors.groupingBy(Transaction::getMerchant,
                Collectors.summingDouble(t -> t.getAmount().doubleValue())))
            .entrySet().stream()
            .sorted(Map.Entry.<String, Double>comparingByValue().reversed())
            .limit(5)
            .map(Map.Entry::getKey)
            .collect(Collectors.toList());
        analytics.setTopMerchants(topMerchants);
        
        // AI-powered insights
        String spendingData = formatSpendingDataForAI(analytics, transactions);
        String aiInsight = agent.analyzeSpendingPattern(spendingData);
        analytics.setAiInsight(aiInsight);
        
        // Generate recommendations
        List<String> recommendations = generateRecommendations(analytics, transactions);
        analytics.setRecommendations(recommendations);
        
        return analytics;
    }
    
    public List<String> detectSpendingAnomalies(String userId) {
        List<Transaction> recent = transactionRepository.findRecentTransactions(userId);
        String transactionData = formatTransactionsForAI(recent);
        String anomalyReport = agent.detectAnomalies(transactionData);
        
        return Arrays.asList(anomalyReport.split("\n"));
    }
    
    private String formatSpendingDataForAI(SpendingAnalytics analytics, 
                                           List<Transaction> transactions) {
        StringBuilder sb = new StringBuilder();
        sb.append("Total Spent: $").append(analytics.getTotalSpent()).append("\n");
        sb.append("Average Transaction: $").append(analytics.getAverageTransaction()).append("\n");
        sb.append("Category Breakdown:\n");
        analytics.getCategoryBreakdown().forEach((k, v) -> 
            sb.append("  - ").append(k).append(": $").append(v).append("\n"));
        sb.append("Number of Transactions: ").append(transactions.size());
        return sb.toString();
    }
    
    private String formatTransactionsForAI(List<Transaction> transactions) {
        return transactions.stream()
            .limit(50)
            .map(t -> String.format("%s: $%.2f at %s (%s)", 
                t.getTransactionDate(), t.getAmount(), t.getMerchant(), t.getCategory()))
            .collect(Collectors.joining("\n"));
    }
    
    private LocalDateTime calculateStartDate(String period, LocalDateTime end) {
        return switch(period.toLowerCase()) {
            case "week" -> end.minusWeeks(1);
            case "month" -> end.minusMonths(1);
            case "quarter" -> end.minusMonths(3);
            case "year" -> end.minusYears(1);
            default -> end.minusMonths(1);
        };
    }
    
    private List<String> generateRecommendations(SpendingAnalytics analytics, 
                                                 List<Transaction> transactions) {
        List<String> recommendations = new ArrayList<>();
        
        // Find highest spending category
        Optional<Map.Entry<String, BigDecimal>> maxCategory = 
            analytics.getCategoryBreakdown().entrySet().stream()
                .max(Map.Entry.comparingByValue());
        
        if (maxCategory.isPresent()) {
            recommendations.add("Your highest spending is in " + 
                maxCategory.get().getKey() + ". Consider setting a budget limit.");
        }
        
        // Check for frequent small transactions
        long smallTransactions = transactions.stream()
            .filter(t -> t.getAmount().compareTo(BigDecimal.valueOf(10)) < 0)
            .count();
        
        if (smallTransactions > 20) {
            recommendations.add("You have many small transactions. " +
                "These add up - consider consolidating purchases.");
        }
        
        return recommendations;
    }
}

// =================================================================================
// Real-time WebSocket Configuration
// =================================================================================

package com.fintech.ai.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.messaging.simp.config.MessageBrokerRegistry;
import org.springframework.web.socket.config.annotation.*;

@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {
    
    @Override
    public void configureMessageBroker(MessageBrokerRegistry config) {
        config.enableSimpleBroker("/topic");
        config.setApplicationDestinationPrefixes("/app");
    }
    
    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws-analytics")
            .setAllowedOriginPatterns("*")
            .withSockJS();
    }
}

// =================================================================================
// REST Controllers
// =================================================================================

package com.fintech.ai.controller;

import com.fintech.ai.model.*;
import com.fintech.ai.service.AIAnalyticsService;
import lombok.RequiredArgsConstructor;
import org.springframework.messaging.simp.SimpMessagingTemplate;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@RestController
@RequestMapping("/api/analytics")
@RequiredArgsConstructor
@CrossOrigin(origins = "*")
public class AnalyticsController {
    
    private final AIAnalyticsService analyticsService;
    private final SimpMessagingTemplate messagingTemplate;
    
    @GetMapping("/spending/{userId}")
    public SpendingAnalytics getSpendingAnalytics(
            @PathVariable String userId,
            @RequestParam(defaultValue = "month") String period) {
        
        SpendingAnalytics analytics = analyticsService
            .generateRealTimeAnalytics(userId, period);
        
        // Send real-time update via WebSocket
        messagingTemplate.convertAndSend(
            "/topic/analytics/" + userId, analytics);
        
        return analytics;
    }
    
    @GetMapping("/anomalies/{userId}")
    public List<String> getAnomalies(@PathVariable String userId) {
        return analyticsService.detectSpendingAnomalies(userId);
    }
    
    @PostMapping("/chat")
    public String chatWithAgent(@RequestBody ChatRequest request) {
        return analyticsService.chatWithFinancialAgent(
            request.getUserId(), request.getMessage());
    }
}

@Data
class ChatRequest {
    private String userId;
    private String message;
}

// =================================================================================
// Real-time Analytics Scheduler
// =================================================================================

package com.fintech.ai.scheduler;

import com.fintech.ai.service.AIAnalyticsService;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.messaging.simp.SimpMessagingTemplate;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

@Component
@RequiredArgsConstructor
@Slf4j
public class RealTimeAnalyticsScheduler {
    
    private final AIAnalyticsService analyticsService;
    private final SimpMessagingTemplate messagingTemplate;
    
    @Scheduled(fixedRate = 30000) // Every 30 seconds
    public void broadcastRealTimeUpdates() {
        // In production, fetch active users from a session manager
        List<String> activeUsers = getActiveUsers();
        
        activeUsers.forEach(userId -> {
            try {
                SpendingAnalytics analytics = analyticsService
                    .generateRealTimeAnalytics(userId, "day");
                
                messagingTemplate.convertAndSend(
                    "/topic/analytics/" + userId, analytics);
                
            } catch (Exception e) {
                log.error("Error broadcasting analytics for user: " + userId, e);
            }
        });
    }
    
    private List<String> getActiveUsers() {
        // Implement logic to get active users
        return List.of("user1", "user2"); // Placeholder
    }
}
